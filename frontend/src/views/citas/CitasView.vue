<script setup>
import { computed, nextTick, onMounted, reactive, ref } from 'vue'
import { ElMessage } from 'element-plus'
import { authState } from '../../api/auth'
import { listarClientes } from '../../api/clientes'
import { listarMascotas } from '../../api/mascotas'
import {
  cancelarCita,
  listarCitas,
  listarServicios,
  modificarCita,
  registrarCita,
} from '../../api/citas'
import { apiFieldErrors, apiMessage } from '../../api/http'
import { esDiaPasado, esFuturo, hoyLocal } from '../../utils/fechas'

const mode = ref('list')
const formRef = ref()
const citas = ref([])
const clientes = ref([])
const mascotas = ref([])
const servicios = ref([])
const selectedCita = ref(null)
const filterDate = ref(hoyLocal())
const loading = ref(false)
const consultado = ref(false)
const saving = ref(false)
const errorMessage = ref('')
const fieldErrors = ref({})
const codigoBuscado = ref('')

const CAMPO_OBLIGATORIO = 'Campo obligatorio'
const HORARIO_NO_DISPONIBLE = 'Horario no disponible, seleccione otro'
const CITA_NO_ENCONTRADA = 'Cita no encontrada'

const emptyForm = () => ({
  idCliente: null,
  idMascota: null,
  idServicio: null,
  fecha: '',
  hora: '',
  motivo: '',
})
const form = reactive(emptyForm())

const rules = {
  idCliente: [{ required: true, message: CAMPO_OBLIGATORIO, trigger: 'change' }],
  idMascota: [{ required: true, message: CAMPO_OBLIGATORIO, trigger: 'change' }],
  idServicio: [{ required: true, message: CAMPO_OBLIGATORIO, trigger: 'change' }],
  fecha: [{ required: true, message: CAMPO_OBLIGATORIO, trigger: 'change' }],
  hora: [{ required: true, message: CAMPO_OBLIGATORIO, trigger: 'change' }],
  motivo: [{ required: true, message: CAMPO_OBLIGATORIO, trigger: 'blur' }],
}

const mascotasDelCliente = computed(() =>
  mascotas.value.filter((mascota) => mascota.idCliente === form.idCliente),
)

// Como el mockup: nombre del veterinario de la sesión, no su usuario.
const nombreVeterinario = computed(() => {
  const user = authState.user
  return [user?.nombre, user?.apellido].filter(Boolean).join(' ') || user?.usuario || ''
})

async function loadCatalogs() {
  const [loadedClients, loadedPets, loadedServices] = await Promise.all([
    listarClientes(),
    listarMascotas(),
    listarServicios(),
  ])
  clientes.value = loadedClients
  mascotas.value = loadedPets
  servicios.value = loadedServices
}

async function loadAppointments(useFilter = true) {
  loading.value = true
  errorMessage.value = ''
  try {
    citas.value = await listarCitas(useFilter ? filterDate.value : '')
    consultado.value = true
  } catch (error) {
    errorMessage.value = apiMessage(error, 'No fue posible cargar las citas')
  } finally {
    loading.value = false
  }
}

async function initialize() {
  loading.value = true
  try {
    await loadCatalogs()
    citas.value = await listarCitas(filterDate.value)
    consultado.value = true
  } catch (error) {
    errorMessage.value = apiMessage(error, 'No fue posible cargar los datos')
  } finally {
    loading.value = false
  }
}

function resetMessages() {
  errorMessage.value = ''
  fieldErrors.value = {}
  formRef.value?.clearValidate()
}

function resetForm() {
  Object.assign(form, emptyForm())
  if (servicios.value.length === 1) form.idServicio = servicios.value[0].idServicio
}

function openList() {
  mode.value = 'list'
  selectedCita.value = null
  codigoBuscado.value = ''
  resetMessages()
  loadAppointments(Boolean(filterDate.value))
}

// Espera a que el formulario nuevo exista y a que terminen las validaciones de los selectores.
async function limpiarErrores() {
  await nextTick()
  await new Promise((resolve) => setTimeout(resolve))
  formRef.value?.clearValidate()
}

async function openCreate() {
  selectedCita.value = null
  resetForm()
  resetMessages()
  mode.value = 'create'
  await limpiarErrores()
}

function onClientChange() {
  form.idMascota = null
}

function loadCitaInForm(cita) {
  selectedCita.value = cita
  codigoBuscado.value = cita ? cita.codigo : codigoBuscado.value
  Object.assign(form, {
    ...emptyForm(),
    idCliente: cita?.idCliente ?? null,
    idMascota: cita?.idMascota ?? null,
    idServicio: cita?.idServicio ?? null,
    fecha: cita ? cita.fechaHora.slice(0, 10) : '',
    hora: cita ? cita.fechaHora.slice(11, 16) : '',
  })
}

async function openEdit(cita) {
  loadCitaInForm(cita)
  resetMessages()
  mode.value = 'edit'
  await limpiarErrores()
}

// Si se cambia el código escrito, la cita cargada deja de valer.
function onCodigoInput(value) {
  if (selectedCita.value && value.trim().toUpperCase() !== selectedCita.value.codigo) {
    loadCitaInForm(null)
    resetMessages()
  }
}

// "Buscar cita registrada" (pág. 104): busca entre las citas programadas por su código.
async function buscarCita() {
  resetMessages()
  const texto = codigoBuscado.value.trim().toUpperCase()
  if (!texto) {
    loadCitaInForm(null)
    errorMessage.value = CITA_NO_ENCONTRADA
    return
  }
  saving.value = true
  try {
    const todas = await listarCitas('')
    const numero = texto.replace(/^CITA-?/, '')
    const cita = todas.find((item) => item.estado === 'PROGRAMADA'
      && (item.codigo === texto || (/^\d+$/.test(numero) && Number(item.codigo.slice(5)) === Number(numero))))
    loadCitaInForm(cita || null)
    if (!cita) errorMessage.value = CITA_NO_ENCONTRADA
    await limpiarErrores()
  } catch (error) {
    errorMessage.value = apiMessage(error, 'No fue posible buscar la cita')
  } finally {
    saving.value = false
  }
}

function openCancel(cita) {
  selectedCita.value = cita
  resetMessages()
  mode.value = 'cancel'
}

function backFromCancel() {
  ElMessage.info('Cancelación anulada; la cita se mantiene')
  openList()
}

function appointmentPayload(includeDetails = true) {
  const payload = {
    idServicio: form.idServicio,
    fechaHora: `${form.fecha}T${form.hora}:00`,
  }
  if (includeDetails) {
    payload.idCliente = form.idCliente
    payload.idMascota = form.idMascota
    payload.motivo = form.motivo
  }
  return payload
}

async function validateForm(properties = undefined) {
  const validation = properties ? formRef.value.validateField(properties) : formRef.value.validate()
  const validationErrors = await validation.then(() => null).catch((errors) => errors || true)
  if (validationErrors) {
    errorMessage.value = 'Complete los campos obligatorios'
    return false
  }
  return true
}

function requireFutureDateTime() {
  if (esFuturo(form.fecha, form.hora)) return true
  errorMessage.value = 'Seleccione una fecha y hora futuras'
  fieldErrors.value.hora = errorMessage.value
  return false
}

async function submitCreate() {
  resetMessages()
  if (!await validateForm()) return
  if (!requireFutureDateTime()) return
  saving.value = true
  try {
    await registrarCita(appointmentPayload(true))
    ElMessage.success('Cita registrada')
    openList()
  } catch (error) {
    errorMessage.value = apiMessage(error, 'No fue posible registrar la cita')
    fieldErrors.value = apiFieldErrors(error)
    if (fieldErrors.value.fechaHora) errorMessage.value = fieldErrors.value.fechaHora
    if (errorMessage.value === HORARIO_NO_DISPONIBLE || fieldErrors.value.fechaHora) {
      fieldErrors.value.hora = errorMessage.value
    }
  } finally {
    saving.value = false
  }
}

async function submitEdit() {
  resetMessages()
  if (!selectedCita.value) {
    errorMessage.value = CITA_NO_ENCONTRADA
    return
  }
  if (!await validateForm(['idServicio', 'fecha', 'hora'])) return
  if (!requireFutureDateTime()) return
  saving.value = true
  try {
    await modificarCita(selectedCita.value.idCita, appointmentPayload(false))
    ElMessage.success('Cita modificada')
    openList()
  } catch (error) {
    errorMessage.value = apiMessage(error, 'No fue posible modificar la cita')
    fieldErrors.value = apiFieldErrors(error)
    if (fieldErrors.value.fechaHora) errorMessage.value = fieldErrors.value.fechaHora
    if (errorMessage.value === HORARIO_NO_DISPONIBLE || fieldErrors.value.fechaHora) {
      fieldErrors.value.hora = errorMessage.value
    }
  } finally {
    saving.value = false
  }
}

async function confirmCancel() {
  saving.value = true
  resetMessages()
  try {
    await cancelarCita(selectedCita.value.idCita)
    ElMessage.success('Cita cancelada')
    openList()
  } catch (error) {
    errorMessage.value = apiMessage(error, 'No fue posible cancelar la cita')
  } finally {
    saving.value = false
  }
}

// DD/MM/AAAA, como el mockup ("30/09/2026").
function formatDate(value) {
  const [anio, mes, dia] = value.slice(0, 10).split('-')
  return `${dia}/${mes}/${anio}`
}

function formatDateTime(value) {
  return `${formatDate(value)}, ${value.slice(11, 16)}`
}

function statusLabel(status) {
  return { PROGRAMADA: 'Programada', ATENDIDA: 'Atendida', CANCELADA: 'Cancelada' }[status] || status
}

onMounted(initialize)
</script>

<template>
  <section class="module-page appointments-page">
    <template v-if="mode === 'list'">
      <header class="module-heading appointments-heading">
        <div>
          <h1>Consultar citas del veterinario</h1>
          <p>Referencias: R5.4, R5.4.1–7</p>
        </div>
        <el-button type="primary" @click="openCreate">Registrar cita</el-button>
      </header>

      <div class="form-panel appointments-panel" v-loading="loading">
        <el-alert v-if="errorMessage" :title="errorMessage" type="error" :closable="false" />
        <el-form label-position="top" @submit.prevent="loadAppointments(true)">
          <div class="form-columns">
            <el-form-item label="Filtrar por día">
              <el-date-picker v-model="filterDate" type="date" format="DD/MM/YYYY" value-format="YYYY-MM-DD" placeholder="" class="full-width" />
            </el-form-item>
          </div>
        </el-form>
        <div class="form-actions appointment-toolbar">
          <el-button type="primary" @click="loadAppointments(true)">Filtrar citas</el-button>
          <el-button plain @click="filterDate = ''; loadAppointments(false)">Ver todas</el-button>
        </div>

        <el-table :data="citas" class="inventory-table appointment-table" empty-text=" ">
          <el-table-column label="Fecha" min-width="125">
            <template #default="scope">{{ formatDate(scope.row.fechaHora) }}</template>
          </el-table-column>
          <el-table-column label="Hora" width="90">
            <template #default="scope">{{ scope.row.fechaHora.slice(11, 16) }}</template>
          </el-table-column>
          <el-table-column prop="cliente" label="Cliente" min-width="160" />
          <el-table-column prop="mascota" label="Mascota" min-width="120" />
          <el-table-column prop="servicio" label="Servicio" min-width="150" />
          <el-table-column label="Estado" width="125">
            <template #default="scope">{{ statusLabel(scope.row.estado) }}</template>
          </el-table-column>
          <el-table-column label="Acciones" width="215" align="right">
            <template #default="scope">
              <div class="table-actions">
                <el-button v-if="scope.row.estado === 'PROGRAMADA'" link class="table-action" @click="openEdit(scope.row)">Modificar</el-button>
                <el-button v-if="scope.row.estado === 'PROGRAMADA'" link class="table-action danger" @click="openCancel(scope.row)">Cancelar</el-button>
              </div>
            </template>
          </el-table-column>
          <template #empty>
            <div v-if="consultado && !loading && !errorMessage" class="empty-appointments inventory-empty">
              No hay citas registradas para la fecha seleccionada
            </div>
          </template>
        </el-table>
      </div>
    </template>

    <template v-else-if="mode === 'create'">
      <header class="module-heading">
        <h1>Registrar cita</h1>
        <p>Referencias: R5.1, R5.1.1–5</p>
      </header>
      <div class="form-panel">
        <el-alert v-if="errorMessage" :title="errorMessage" type="error" :closable="false" />
        <el-form
          ref="formRef"
          :model="form"
          :rules="rules"
          label-position="top"
          hide-required-asterisk
          @submit.prevent="submitCreate"
        >
          <div class="form-columns">
            <el-form-item label="Cliente" prop="idCliente" :error="fieldErrors.idCliente">
              <el-select v-model="form.idCliente" filterable class="full-width" placeholder="" @change="onClientChange">
                <el-option v-for="cliente in clientes" :key="cliente.idCliente" :label="`${cliente.nombre} ${cliente.apellido}`" :value="cliente.idCliente" />
              </el-select>
            </el-form-item>
            <el-form-item label="Mascota" prop="idMascota" :error="fieldErrors.idMascota">
              <el-select v-model="form.idMascota" filterable class="full-width" placeholder="" :disabled="!form.idCliente">
                <el-option v-for="mascota in mascotasDelCliente" :key="mascota.idMascota" :label="mascota.nombre" :value="mascota.idMascota" />
              </el-select>
            </el-form-item>
            <el-form-item label="Veterinario">
              <el-input :model-value="nombreVeterinario" readonly />
            </el-form-item>
            <el-form-item label="Servicio solicitado" prop="idServicio" :error="fieldErrors.idServicio">
              <el-select v-model="form.idServicio" class="full-width" placeholder="">
                <el-option v-for="servicio in servicios" :key="servicio.idServicio" :label="servicio.nombre" :value="servicio.idServicio" />
              </el-select>
            </el-form-item>
            <el-form-item label="Fecha" prop="fecha" :error="fieldErrors.fecha">
              <el-date-picker v-model="form.fecha" type="date" format="DD/MM/YYYY" value-format="YYYY-MM-DD" placeholder="" :disabled-date="esDiaPasado" class="full-width" />
            </el-form-item>
            <el-form-item label="Hora" prop="hora" :error="fieldErrors.hora">
              <el-time-picker v-model="form.hora" format="HH:mm" value-format="HH:mm" placeholder="" class="full-width" />
            </el-form-item>
            <el-form-item label="Motivo" prop="motivo" :error="fieldErrors.motivo">
              <el-input v-model="form.motivo" maxlength="255" />
            </el-form-item>
          </div>
          <div class="form-actions">
            <el-button type="primary" native-type="submit" :loading="saving">Registrar cita</el-button>
            <el-button plain @click="openList">Cancelar</el-button>
          </div>
        </el-form>
      </div>
    </template>

    <template v-else-if="mode === 'edit'">
      <header class="module-heading">
        <h1>Modificar cita</h1>
        <p>Referencias: R5.2, R5.2.1–5</p>
      </header>
      <div class="form-panel">
        <el-alert v-if="errorMessage" :title="errorMessage" type="error" :closable="false" />
        <el-form
          ref="formRef"
          :model="form"
          :rules="rules"
          label-position="top"
          hide-required-asterisk
          @submit.prevent="submitEdit"
        >
          <div class="form-columns">
            <el-form-item label="Buscar cita registrada">
              <el-input v-model="codigoBuscado" maxlength="20" @input="onCodigoInput" @keydown.enter.prevent="buscarCita" />
            </el-form-item>
            <el-form-item label="Cliente y mascota">
              <el-input :model-value="selectedCita ? `${selectedCita.cliente} — ${selectedCita.mascota}` : ''" readonly />
            </el-form-item>
            <el-form-item label="Servicio" prop="idServicio" :error="fieldErrors.idServicio">
              <el-select v-model="form.idServicio" class="full-width" placeholder="" :disabled="!selectedCita">
                <el-option v-for="servicio in servicios" :key="servicio.idServicio" :label="servicio.nombre" :value="servicio.idServicio" />
              </el-select>
            </el-form-item>
            <el-form-item label="Fecha" prop="fecha" :error="fieldErrors.fecha">
              <el-date-picker v-model="form.fecha" type="date" format="DD/MM/YYYY" value-format="YYYY-MM-DD" placeholder="" :disabled-date="esDiaPasado" :disabled="!selectedCita" class="full-width" />
            </el-form-item>
            <el-form-item label="Hora" prop="hora" :error="fieldErrors.hora">
              <el-time-picker v-model="form.hora" format="HH:mm" value-format="HH:mm" placeholder="" :disabled="!selectedCita" class="full-width" />
            </el-form-item>
          </div>
          <div class="form-actions">
            <el-button type="primary" :loading="saving && !selectedCita" @click="buscarCita">Buscar cita</el-button>
            <el-button plain native-type="submit" :loading="saving && Boolean(selectedCita)">Guardar cambios</el-button>
            <el-button plain @click="openList">Cancelar</el-button>
          </div>
        </el-form>
      </div>
    </template>

    <template v-else>
      <header class="module-heading">
        <h1>Cancelar cita</h1>
        <p>Referencias: R5.3, R5.3.1–4</p>
      </header>
      <div class="form-panel delete-panel">
        <el-alert v-if="errorMessage" :title="errorMessage" type="error" :closable="false" />
        <h2>¿Cancelar esta cita?</h2>
        <el-form label-position="top" @submit.prevent>
          <div class="form-columns">
            <el-form-item label="Buscar cita"><el-input :model-value="selectedCita.codigo" readonly /></el-form-item>
            <el-form-item label="Cliente y mascota"><el-input :model-value="`${selectedCita.cliente} — ${selectedCita.mascota}`" readonly /></el-form-item>
            <el-form-item label="Fecha y hora"><el-input :model-value="formatDateTime(selectedCita.fechaHora)" readonly /></el-form-item>
            <el-form-item label="Servicio"><el-input :model-value="selectedCita.servicio" readonly /></el-form-item>
          </div>
        </el-form>
        <div class="form-actions">
          <el-button type="primary" :loading="saving" @click="confirmCancel">Sí, cancelar cita</el-button>
          <el-button plain @click="backFromCancel">Volver al listado</el-button>
        </div>
        <p class="form-help">Si no confirmas, la cita permanece programada.</p>
      </div>
    </template>
  </section>
</template>
