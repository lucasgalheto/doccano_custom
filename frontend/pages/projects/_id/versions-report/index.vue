<template>
  <v-card>
    <v-card-title class="pb-0">
      <h1 class="text-h4">Versions Report</h1>
      <v-spacer />
      <div class="d-flex justify-end mb-4">
        <v-btn
          :loading="isExporting"
          color="primary"
          class="mr-2"
          @click="exportToCsv"
        >
          <v-icon left>
            {{ mdiDownload }}
          </v-icon>
          Export CSV
        </v-btn>
        <v-btn
          :loading="isExportingPdf"
          color="secondary"
          @click="exportToPdf"
        >
          <v-icon left>
            {{ mdiFilePdfBox }}
          </v-icon>
          Export PDF
        </v-btn>
      </div>
    </v-card-title>

    <!-- Filtros -->
    <v-card-text>
            <v-row>
        <v-col cols="12" md="4">
          <v-select
            v-model="filters.version"
            :items="versionOptions"
            label="Filter by Version"
            clearable
            outlined
            dense
            @change="loadReport"
          />
        </v-col>
        <v-col cols="12" md="4">
          <v-select
            v-model="filters.status"
            :items="statusOptions"
            label="Filter by Status"
            clearable
            outlined
            dense
            @change="loadReport"
          />
        </v-col>
        <v-col cols="12" md="4">
          <v-btn
            color="secondary"
            outlined
            @click="clearFilters"
          >
            <v-icon left>{{ mdiFilterRemove }}</v-icon>
            Clear Filters
          </v-btn>
        </v-col>
      </v-row>
    </v-card-text>

    <!-- Loading -->
    <div v-if="loading" class="text-center pa-4">
      <v-progress-circular
        indeterminate
        color="primary"
        size="64"
      />
      <div class="mt-2">Loading report...</div>
    </div>

    <!-- Relatório por versão -->
    <div v-else>
      <div v-for="version in reportData.versions" :key="version.version" class="mb-6">
        <!-- Header da versão -->
        <v-card-subtitle class="text-h5 pa-4 bg-grey lighten-4">
          <v-row align="center">
            <v-col>
              <v-chip
                :color="version.version === reportData.current_version ? 'primary' : 'grey'"
                label
                small
                class="mr-2"
              >
                Version {{ version.version }}
              </v-chip>
              <span class="text-subtitle-1">
                Created {{ formatDate(version.created_at) }}
                <span v-if="version.created_by">by {{ version.created_by }}</span>
              </span>
            </v-col>
            <v-col cols="auto">
              <v-chip
                color="info"
                outlined
                small
                class="mr-2"
              >
                {{ version.total_examples }} examples
              </v-chip>
              <v-chip
                v-if="version.discrepant_examples > 0"
                color="error"
                outlined
                small
                class="mr-2"
              >
                {{ version.discrepant_examples }} discrepant
              </v-chip>
              <v-chip
                v-if="version.non_discrepant_examples > 0"
                color="success"
                outlined
                small
              >
                {{ version.non_discrepant_examples }} non-discrepant
              </v-chip>
            </v-col>
          </v-row>
        </v-card-subtitle>

        <!-- Tabela de exemplos -->
        <v-data-table
          :headers="headers"
          :items="version.examples"
          :items-per-page="10"
          class="elevation-1"
          :loading="loading"
        >
          <!-- Text preview -->
          <template #[`item.example_text`]="{ item }">
            <span class="text-truncate" style="max-width: 300px; display: block;">
              {{ item.example_text }}
            </span>
          </template>

          <!-- Label percentages with abstention -->
          <template #[`item.label_percentages`]="{ item }">
            <div class="d-flex flex-wrap gap-1">
              <v-chip
                v-for="(data, label) in item.label_percentages"
                :key="label"
                small
                outlined
                class="ma-1"
              >
                {{ label }} ({{ calculateLabelPercentage(item, data) }}%)
              </v-chip>
              <!-- Abstention chip always shown -->
              <v-chip
                small
                outlined
                color="grey"
                class="ma-1"
              >
                Abstention ({{ calculateAbstentionPercentage(item) }}%)
              </v-chip>
            </div>
          </template>

          <!-- Discrepancy indicator -->
          <template #[`item.has_discrepancy`]="{ item }">
            <v-chip
              :color="item.has_discrepancy ? 'error' : 'success'"
              small
              text-color="white"
            >
              {{ item.has_discrepancy ? 'Discrepant' : 'Non Discrepant' }}
            </v-chip>
          </template>
        </v-data-table>
      </div>

      <!-- Empty state -->
      <div v-if="reportData.versions.length === 0" class="text-center pa-8">
        <v-icon size="64" color="grey">{{ mdiFileDocumentOutline }}</v-icon>
        <div class="text-h6 mt-2 grey--text">No versions found</div>
        <div class="text-body-2 grey--text">Try adjusting your filters or create some versions first.</div>
      </div>
    </div>
  </v-card>
</template>

<script>
import {
  mdiDownload,
  mdiFilterRemove,
  mdiFileDocumentOutline,
  mdiFilePdfBox
} from '@mdi/js'

export default {
  name: 'VersionsReport',
  layout: 'project',
  middleware: ['check-auth', 'auth', 'setCurrentProject'],

  data() {
    return {
      loading: false,
      isExporting: false,
      isExportingPdf: false,
      reportData: {
        project_id: null,
        project_name: '',
        current_version: 1,
        threshold: 0,
        versions: []
      },
      filters: {
        version: null,
        status: null
      },
      headers: [
        {
          text: 'Text',
          value: 'example_text',
          width: 300,
          sortable: false
        },
        {
          text: 'Label Percentages',
          value: 'label_percentages',
          width: 250,
          sortable: false
        },
        {
          text: 'Discrepancy',
          value: 'has_discrepancy',
          width: 130
        },
        {
          text: 'Total Annotations',
          value: 'total_annotations',
          width: 120
        }
      ],
      mdiDownload,
      mdiFilterRemove,
      mdiFileDocumentOutline,
      mdiFilePdfBox
    }
  },

  computed: {
    projectId() {
      return this.$route.params.id
    },

    versionOptions() {
      const versions = this.reportData.versions.map(v => ({
        text: `Version ${v.version}`,
        value: v.version
      }))
      return versions
    },

    statusOptions() {
      return [
        { text: 'Discrepant', value: 'discrepant' },
        { text: 'Non Discrepant', value: 'non_discrepant' }
      ]
    }
  },

  async mounted() {
    await this.loadReport()
  },

  methods: {
    async loadReport() {
      try {
        this.loading = true
        this.reportData = await this.$repositories.project.getVersionsReport(this.projectId, this.filters)
      } catch (error) {
        console.error('Error loading versions report:', error)
        this.$store.dispatch('notification/setNotification', {
          color: 'error',
          text: 'Error loading versions report'
        })
      } finally {
        this.loading = false
      }
    },

    exportToCsv() {
      this.isExporting = true
      this.$repositories.project.exportVersionsReport(this.projectId, this.filters)
        .then(() => {
          this.$store.dispatch('notification/setNotification', {
            color: 'success',
            text: 'Report exported successfully'
          })
        })
        .catch((error) => {
          console.error('Error exporting report:', error)
          this.$store.dispatch('notification/setNotification', {
            color: 'error',
            text: 'Error exporting report'
          })
        })
        .finally(() => {
          this.isExporting = false
        })
    },

    exportToPdf() {
      this.isExportingPdf = true
      this.$repositories.project.exportVersionsReportPdf(this.projectId, this.filters)
        .then(() => {
          this.$store.dispatch('notification/setNotification', {
            color: 'success',
            text: 'Report exported successfully'
          })
        })
        .catch((error) => {
          console.error('Error exporting report:', error)
          this.$store.dispatch('notification/setNotification', {
            color: 'error',
            text: 'Error exporting report'
          })
        })
        .finally(() => {
          this.isExportingPdf = false
        })
    },

    clearFilters() {
      this.filters = {
        version: null,
        status: null
      }
      this.loadReport()
    },

    formatDate(dateString) {
      return new Date(dateString).toLocaleDateString('pt-PT', {
        year: 'numeric',
        month: 'short',
        day: 'numeric',
        hour: '2-digit',
        minute: '2-digit'
      })
    },

    calculateLabelPercentage(item, labelData) {
      // Calcular percentagem baseada no total de usuários assignados, não apenas nos que responderam
      const totalAssignedUsers = item.assigned_users ? item.assigned_users.length : 0
      
      if (totalAssignedUsers === 0) {
        return 0
      }

      const labelCount = labelData.count || 0
      const percentage = (labelCount / totalAssignedUsers) * 100

      return Math.round(percentage)
    },

    calculateAbstentionPercentage(item) {
      // Calcular com base nos dados disponíveis
      const totalAssignedUsers = item.assigned_users ? item.assigned_users.length : 0
      
      // Se não há usuários assignados, abstention é 0%
      if (totalAssignedUsers === 0) {
        return 0
      }

      // Calcular usuários que responderam somando os counts de todas as labels
      let usersWhoResponded = 0
      if (item.label_percentages) {
        Object.values(item.label_percentages).forEach(data => {
          if (data.count) {
            usersWhoResponded += data.count
          }
        })
      }

      // Calcular usuários que não responderam (abstiveram-se)
      const abstentionUsers = Math.max(0, totalAssignedUsers - usersWhoResponded)
      const abstentionPercentage = (abstentionUsers / totalAssignedUsers) * 100

      return Math.round(abstentionPercentage)
    }
  }
}
</script>

<style scoped>
.gap-1 > * {
  margin: 2px;
}
</style> 