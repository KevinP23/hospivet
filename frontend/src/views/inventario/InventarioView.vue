<script setup>
import { nextTick, onMounted, reactive, ref } from 'vue'
import { ElMessage } from 'element-plus'
import {
  actualizarStock,
  agregarProducto,
  eliminarProducto,
  listarProductos,
} from '../../api/inventario'
import { apiFieldErrors, apiMessage } from '../../api/http'

const CAMPO_OBLIGATORIO = 'Campo obligatorio'
const PRECIO_CANTIDAD_INVALIDOS = 'Precio o cantidad inválidos'
const CANTIDAD_INVALIDA = 'Cantidad inválida'

const mode = ref('list')
const loading = ref(false)
const saving = ref(false)
const productos = ref([])
const consultado = ref(false)
const errorMessage = ref('')
const fieldErrors = ref({})

const filtros = reactive({ buscar: '' })
const addFormRef = ref()
const addForm = reactive({
  nombre: '', categoria: '', descripcion: '', precio: '', cantidadInicial: '', stockMinimo: '',
})
const selectedProduct = ref(null)
const stockSearchRef = ref()
const stockSearch = ref('')
const nuevaCantidad = ref('')

const addRules = {
  nombre: [{ required: true, message: CAMPO_OBLIGATORIO, trigger: 'blur' }],
  categoria: [{ required: true, message: CAMPO_OBLIGATORIO, trigger: 'blur' }],
  precio: [
    { required: true, message: CAMPO_OBLIGATORIO, trigger: 'blur' },
    { validator: validatePositive, trigger: 'blur' },
  ],
  cantidadInicial: [
    { required: true, message: CAMPO_OBLIGATORIO, trigger: 'blur' },
    { validator: validatePositiveInteger, trigger: 'blur' },
  ],
  stockMinimo: [
    { required: true, message: CAMPO_OBLIGATORIO, trigger: 'blur' },
    { validator: validateNonNegativeInteger, trigger: 'blur' },
  ],
}

function validatePositive(_rule, value, callback) {
  if (!Number.isFinite(Number(value)) || Number(value) <= 0) callback(new Error(PRECIO_CANTIDAD_INVALIDOS))
  else callback()
}

function validatePositiveInteger(_rule, value, callback) {
  if (!Number.isInteger(Number(value)) || Number(value) <= 0) callback(new Error(PRECIO_CANTIDAD_INVALIDOS))
  else callback()
}

function validateNonNegativeInteger(_rule, value, callback) {
  if (!Number.isInteger(Number(value)) || Number(value) < 0) callback(new Error(PRECIO_CANTIDAD_INVALIDOS))
  else callback()
}

function resetMessages() {
  errorMessage.value = ''
  fieldErrors.value = {}
}

async function load() {
  loading.value = true
  resetMessages()
  try {
    productos.value = await listarProductos({ buscar: filtros.buscar || undefined })
    consultado.value = true
  } catch (error) {
    errorMessage.value = apiMessage(error, 'No fue posible consultar el inventario')
  } finally {
    loading.value = false
  }
}

function openList() {
  mode.value = 'list'
  selectedProduct.value = null
  stockSearch.value = ''
  nuevaCantidad.value = ''
  resetMessages()
  load()
}

async function openAdd() {
  Object.assign(addForm, {
    nombre: '', categoria: '', descripcion: '', precio: '', cantidadInicial: '', stockMinimo: '',
  })
  resetMessages()
  mode.value = 'add'
  await nextTick()
  addFormRef.value?.clearValidate()
}

async function submitAdd() {
  resetMessages()
  const validationErrors = await addFormRef.value.validate().then(() => null).catch((errors) => errors)
  if (validationErrors) {
    const faltaObligatorio = Object.values(validationErrors).some((errors) =>
      errors.some((error) => error.message === CAMPO_OBLIGATORIO),
    )
    if (faltaObligatorio) {
      // Como el mockup (pág. 83): con obligatorios vacíos solo se marcan esos campos.
      const soloInvalidos = Object.keys(validationErrors).filter((field) =>
        validationErrors[field].every((error) => error.message === PRECIO_CANTIDAD_INVALIDOS),
      )
      if (soloInvalidos.length) addFormRef.value.clearValidate(soloInvalidos)
      errorMessage.value = 'Complete los campos obligatorios'
    } else {
      errorMessage.value = PRECIO_CANTIDAD_INVALIDOS
    }
    return
  }

  saving.value = true
  try {
    await agregarProducto({
      ...addForm,
      precio: Number(addForm.precio),
      cantidadInicial: Number(addForm.cantidadInicial),
      stockMinimo: Number(addForm.stockMinimo),
    })
    ElMessage.success('Producto agregado')
    openList()
  } catch (error) {
    errorMessage.value = apiMessage(error, 'No fue posible guardar el producto')
    fieldErrors.value = apiFieldErrors(error)
  } finally {
    saving.value = false
  }
}

function productLabel(producto) {
  return `${producto.codigo} — ${producto.nombre}`
}

// "AMX-250 — Amoxicilina 250 mg" se busca por su código.
function criterionOf(text) {
  const value = (text || '').trim()
  return value.includes(' — ') ? value.split(' — ')[0].trim() : value
}

function openStock(producto = null) {
  selectedProduct.value = producto
  stockSearch.value = producto ? productLabel(producto) : ''
  nuevaCantidad.value = producto?.stockActual ?? ''
  resetMessages()
  mode.value = 'stock'
}

function selectStockProduct(producto) {
  selectedProduct.value = producto
  nuevaCantidad.value = producto ? producto.stockActual : ''
  if (producto) stockSearch.value = productLabel(producto)
}

// Si se cambia el texto del buscador, el producto elegido deja de valer.
function onStockSearchInput(value) {
  if (selectedProduct.value && value !== productLabel(selectedProduct.value)) {
    selectStockProduct(null)
    resetMessages()
  }
}

// Las coincidencias se sugieren dentro del mismo buscador, sin campos extra.
async function stockSuggestions(query, callback) {
  const criterion = criterionOf(query)
  if (!criterion) {
    callback([])
    return
  }
  try {
    const matches = await listarProductos({ buscar: criterion })
    callback(matches.map((producto) => ({ value: productLabel(producto), producto })))
  } catch {
    callback([])
  }
}

// Busca por parte del nombre o código en todo el inventario, sin depender del listado.
async function findStockProduct() {
  resetMessages()
  const criterion = criterionOf(stockSearch.value)
  selectStockProduct(null)
  if (!criterion) {
    errorMessage.value = 'Producto no encontrado'
    return
  }

  saving.value = true
  try {
    const matches = await listarProductos({ buscar: criterion })
    const lower = criterion.toLowerCase()
    const exact = matches.find((producto) =>
      producto.codigo.toLowerCase() === lower || producto.nombre.toLowerCase() === lower,
    )
    if (matches.length === 0) errorMessage.value = 'Producto no encontrado'
    else if (matches.length === 1 || exact) selectStockProduct(exact || matches[0])
    else stockSearchRef.value?.focus()
  } catch (error) {
    errorMessage.value = apiMessage(error, 'No fue posible buscar el producto')
  } finally {
    saving.value = false
  }
}

async function submitStock() {
  resetMessages()
  if (!selectedProduct.value) {
    errorMessage.value = 'Producto no encontrado'
    return
  }
  const cantidad = String(nuevaCantidad.value ?? '').trim()
  if (!cantidad || !Number.isInteger(Number(cantidad)) || Number(cantidad) < 0) {
    errorMessage.value = CANTIDAD_INVALIDA
    fieldErrors.value = { nuevaCantidad: CANTIDAD_INVALIDA }
    return
  }

  saving.value = true
  try {
    await actualizarStock(selectedProduct.value.idProducto, Number(cantidad))
    ElMessage.success('Stock actualizado')
    openList()
  } catch (error) {
    errorMessage.value = apiMessage(error, 'No fue posible actualizar el stock')
    fieldErrors.value = apiFieldErrors(error)
  } finally {
    saving.value = false
  }
}

function openDelete(producto) {
  selectedProduct.value = producto
  resetMessages()
  mode.value = 'delete'
}

function cancelDelete() {
  ElMessage.info('Operación cancelada; el producto se conserva')
  openList()
}

async function confirmDelete() {
  if (!selectedProduct.value) return
  saving.value = true
  resetMessages()
  try {
    await eliminarProducto(selectedProduct.value.idProducto)
    ElMessage.success('Producto eliminado del listado activo')
    openList()
  } catch (error) {
    errorMessage.value = apiMessage(error, 'No fue posible eliminar el producto')
  } finally {
    saving.value = false
  }
}

function money(value) {
  return new Intl.NumberFormat('es-BO', { style: 'currency', currency: 'BOB' }).format(value)
}

function statusLabel(status) {
  return { DISPONIBLE: 'Disponible', STOCK_BAJO: 'Stock bajo', AGOTADO: 'Agotado' }[status] || status
}

onMounted(load)
</script>

<template>
  <section class="module-page inventory-page">
    <template v-if="mode === 'list'">
      <header class="module-heading">
        <h1>Consultar inventario</h1>
        <p>Referencias: R4.1, R4.1.1–3</p>
      </header>

      <div class="form-panel inventory-panel">
        <el-alert v-if="errorMessage" :title="errorMessage" type="error" :closable="false" />
        <el-form label-position="top" @submit.prevent="load">
          <div class="form-columns">
            <el-form-item label="Buscar producto">
              <el-input v-model="filtros.buscar" placeholder="Nombre o código" />
            </el-form-item>
          </div>
        </el-form>
        <div class="form-actions inventory-toolbar">
          <el-button type="primary" @click="load">Buscar</el-button>
          <el-button plain @click="openAdd">Agregar producto</el-button>
        </div>

        <el-table :data="productos" v-loading="loading" class="inventory-table" empty-text=" ">
          <el-table-column prop="nombre" label="Producto" min-width="240" />
          <el-table-column prop="categoria" label="Categoría" min-width="145" />
          <el-table-column label="Precio" width="140">
            <template #default="scope">{{ money(scope.row.precio) }}</template>
          </el-table-column>
          <el-table-column prop="stockActual" label="Existencia" width="130" />
          <el-table-column label="Estado" width="135">
            <template #default="scope">{{ statusLabel(scope.row.estado) }}</template>
          </el-table-column>
          <el-table-column label="Acciones" width="215" align="right">
            <template #default="scope">
              <el-button link class="table-action" @click="openStock(scope.row)">Stock</el-button>
              <el-button link class="table-action danger" @click="openDelete(scope.row)">Eliminar</el-button>
            </template>
          </el-table-column>
          <template #empty>
            <div v-if="consultado && !loading" class="empty-appointments inventory-empty">No hay productos registrados</div>
          </template>
        </el-table>
      </div>
    </template>

    <template v-else-if="mode === 'add'">
      <header class="module-heading">
        <h1>Agregar producto</h1>
        <p>Referencias: R4.2, R4.2.1–6</p>
      </header>
      <div class="form-panel">
        <el-alert v-if="errorMessage" :title="errorMessage" type="error" :closable="false" />
        <el-form
          ref="addFormRef"
          :model="addForm"
          :rules="addRules"
          label-position="top"
          hide-required-asterisk
          novalidate
          @submit.prevent="submitAdd"
        >
          <div class="form-columns">
            <el-form-item label="Nombre del producto" prop="nombre" :error="fieldErrors.nombre">
              <el-input v-model="addForm.nombre" maxlength="100" />
            </el-form-item>
            <el-form-item label="Categoría" prop="categoria" :error="fieldErrors.categoria">
              <el-input v-model="addForm.categoria" maxlength="60" />
            </el-form-item>
            <el-form-item label="Descripción" prop="descripcion" :error="fieldErrors.descripcion">
              <el-input v-model="addForm.descripcion" maxlength="255" />
            </el-form-item>
            <el-form-item label="Precio en Bs" prop="precio" :error="fieldErrors.precio">
              <el-input v-model="addForm.precio" type="number" min="0" step="0.01" />
            </el-form-item>
            <el-form-item label="Cantidad inicial" prop="cantidadInicial" :error="fieldErrors.cantidadInicial">
              <el-input v-model="addForm.cantidadInicial" type="number" min="0" step="1" />
            </el-form-item>
            <el-form-item label="Stock mínimo" prop="stockMinimo" :error="fieldErrors.stockMinimo">
              <el-input v-model="addForm.stockMinimo" type="number" min="0" step="1" />
            </el-form-item>
          </div>
          <div class="form-actions">
            <el-button type="primary" native-type="submit" :loading="saving">Guardar producto</el-button>
            <el-button plain @click="openList">Cancelar</el-button>
          </div>
        </el-form>
      </div>
    </template>

    <template v-else-if="mode === 'stock'">
      <header class="module-heading">
        <h1>Actualizar stock</h1>
        <p>Referencias: R4.4, R4.4.1–7</p>
      </header>
      <div class="form-panel">
        <el-alert v-if="errorMessage" :title="errorMessage" type="error" :closable="false" />
        <el-form label-position="top" @submit.prevent="findStockProduct">
          <div class="form-columns">
            <el-form-item label="Buscar producto">
              <el-autocomplete
                ref="stockSearchRef"
                v-model="stockSearch"
                :fetch-suggestions="stockSuggestions"
                :trigger-on-focus="false"
                placeholder="Código o nombre"
                class="full-width"
                @input="onStockSearchInput"
                @select="(item) => selectStockProduct(item.producto)"
                @keyup.enter="findStockProduct"
              />
            </el-form-item>
            <el-form-item label="Existencia actual">
              <el-input :model-value="selectedProduct ? `${selectedProduct.stockActual} unidades` : '—'" readonly />
            </el-form-item>
            <el-form-item label="Nueva cantidad" :error="fieldErrors.nuevaCantidad">
              <el-input
                v-model="nuevaCantidad"
                type="number"
                min="0"
                step="1"
                :placeholder="selectedProduct ? '' : '—'"
                :readonly="!selectedProduct"
              />
            </el-form-item>
          </div>
        </el-form>
        <div class="form-actions">
          <el-button type="primary" :loading="saving && !selectedProduct" @click="findStockProduct">Buscar producto</el-button>
          <el-button v-if="selectedProduct" plain :loading="saving" @click="submitStock">Guardar cambios</el-button>
          <el-button plain @click="openList">Cancelar</el-button>
        </div>
        <p class="form-help">Ingresa una cantidad numérica no negativa.</p>
      </div>
    </template>

    <template v-else>
      <header class="module-heading">
        <h1>Eliminar producto</h1>
        <p>Referencias: R4.3, R4.3.1–4</p>
      </header>
      <div class="form-panel delete-panel">
        <el-alert v-if="errorMessage" :title="errorMessage" type="error" :closable="false" />
        <h2>¿Eliminar este producto del inventario?</h2>
        <el-form label-position="top" @submit.prevent>
          <div class="form-columns">
            <el-form-item label="Producto seleccionado">
              <el-input :model-value="selectedProduct?.nombre" readonly />
            </el-form-item>
            <el-form-item label="Existencia actual">
              <el-input :model-value="`${selectedProduct?.stockActual ?? 0} unidades`" readonly />
            </el-form-item>
          </div>
        </el-form>
        <div class="form-actions">
          <el-button type="primary" :loading="saving" @click="confirmDelete">Sí, eliminar producto</el-button>
          <el-button plain @click="cancelDelete">Cancelar</el-button>
        </div>
        <p class="form-help">Si cancelas, el producto se conserva y vuelves al listado de inventario.</p>
      </div>
    </template>
  </section>
</template>
