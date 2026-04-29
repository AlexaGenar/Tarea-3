<template>
  <div class="browser-frame">
    <table class="layout-table">
      <tr>
        <td class="left-panel">
          <div class="panel-title">All Contacts</div>
          <ul class="contacts-list">
            <li
              v-for="(contacto, indice) in contactos"
              :key="indice"
              :class="{ selected: indiceSeleccionado === indice }"
              v-on:click="seleccionar(indice)"
            >
              {{ contacto.nombre || '(sin nombre)' }}
            </li>
          </ul>
          <div style="text-align:right;">
            <button class="btn" v-on:click="agregar">Add</button>
          </div>
        </td>
        <td class="divider-col"></td>
        <td class="right-panel">
          <table class="fields-table">
            <!-- Asegurando que todas las filas <tr> están dentro de <tbody> -->
            <tbody>
              <tr>
                <td class="label-cell">name:</td>
                <td><input type="text" v-model="formulario.nombre" /></td>
              </tr>
              <tr>
                <td class="label-cell">work:</td>
                <td><input type="text" v-model="formulario.trabajo" /></td>
              </tr>
              <tr>
                <td class="label-cell">mobile:</td>
                <td><input type="text" v-model="formulario.celular" /></td>
              </tr>
              <tr>
                <td class="label-cell">email:</td>
                <td><input type="text" v-model="formulario.email" /></td>
              </tr>
              <tr>
                <td class="label-cell">address:</td>
                <td><textarea v-model="formulario.direccion"></textarea></td>
              </tr>
            </tbody>
          </table>
          <div class="status-msg">{{ mensajeEstado }}</div>
          <div class="action-row">
            <button class="btn btn-delete" v-on:click="eliminar">Delete</button>
            <button class="btn btn-save"   v-on:click="guardar">Save</button>
          </div>
        </td>
      </tr>
    </table>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      contactos: [
        { nombre: 'Gonzalo Gonzalez', trabajo: '2222-1111', celular: '8888-7777', email: 'gonzalo@mail.com', direccion: 'San José, CR' },
        { nombre: 'Mario Maroto', trabajo: '2233-4455', celular: '8765-4321', email: 'mario@mail.com', direccion: 'Heredia, CR' },
        { nombre: 'Rodrigo Rodriguez',trabajo: '2244-5566', celular: '8654-3210', email: 'rodrigo@mail.com', direccion: 'Alajuela, CR' },
        { nombre: 'Zara Soto', trabajo: '2255-6677', celular: '8543-2109', email: 'zara@mail.com', direccion: 'Cartago, CR' }
      ],
      indiceSeleccionado: 0,
      formulario: {
        nombre: 'Gonzalo Gonzalez',
        trabajo: '2222-1111',
        celular: '8888-7777',
        email: 'gonzalo@mail.com',
        direccion: 'San José, CR'
      },
      mensajeEstado: ''
    }
  },
  methods: {
    cargarFormulario: function (indice) {
      const c = this.contactos[indice]
      this.formulario.nombre = c.nombre
      this.formulario.trabajo = c.trabajo
      this.formulario.celular = c.celular
      this.formulario.email = c.email
      this.formulario.direccion = c.direccion
    },
    limpiarFormulario: function () {
      this.formulario.nombre = ''
      this.formulario.trabajo = ''
      this.formulario.celular = ''
      this.formulario.email = ''
      this.formulario.direccion = ''
    },
    seleccionar: function (indice) {
      this.indiceSeleccionado = indice
      this.cargarFormulario(indice)
      this.mensajeEstado = ''
    },
    agregar: function () {
      this.contactos.push({
        nombre: '', trabajo: '', celular: '', email: '', direccion: ''
      })
      this.indiceSeleccionado = this.contactos.length - 1
      this.limpiarFormulario()
      this.mensajeEstado = 'New contact. Complete and save.'
    },
    guardar: function () {
      if (this.indiceSeleccionado < 0) return
      this.contactos[this.indiceSeleccionado] = {
        nombre: this.formulario.nombre,
        trabajo: this.formulario.trabajo,
        celular: this.formulario.celular,
        email: this.formulario.email,
        direccion: this.formulario.direccion
      }
      this.mensajeEstado = '¡Saved successfully!'
      setTimeout(() => { this.mensajeEstado = '' }, 2000)
    },
    eliminar: function () {
      if (this.contactos.length === 0) return
      this.contactos.splice(this.indiceSeleccionado, 1)

      if (this.contactos.length === 0) {
        this.indiceSeleccionado = -1
        this.limpiarFormulario()
        this.mensajeEstado = 'There are no contacts.'
      } else {
        if (this.indiceSeleccionado >= this.contactos.length) {
          this.indiceSeleccionado = this.contactos.length - 1
        }
        this.cargarFormulario(this.indiceSeleccionado)
        this.mensajeEstado = 'Contact deleted.'
        setTimeout(() => { this.mensajeEstado = '' }, 2000)
      }
    }
  }
}
</script>

<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: 'Courier New', Courier, monospace;
  background: #e8e8e8;
  display: flex;
  align-items: flex-start;
  justify-content: center;
  min-height: 100vh;
  padding: 2rem;
}

.browser-frame {
  background: #f5f5f5;
  border: 2px solid #999;
  border-radius: 8px;
  width: 680px;
  overflow: hidden;
  box-shadow: 0 4px 24px rgba(0,0,0,0.15);
}

.layout-table {
  width: 100%;
  border-collapse: collapse;
  padding: 20px;
}

.layout-table td {
  vertical-align: top;
  padding: 8px;
}

.divider-col {
  width: 1px;
  background: #ccc;
  padding: 0 !important;
}

.panel-title {
  font-size: 14px;
  font-weight: bold;
  color: #333;
  margin-bottom: 8px;
}

.contacts-list {
  border: 1px solid #999;
  background: white;
  height: 200px;
  overflow-y: auto;
  font-size: 13px;
  width: 200px;
  margin-bottom: 8px;
}

.contacts-list li {
  list-style: none;
  padding: 5px 8px;
  cursor: pointer;
  border-bottom: 1px solid #f0f0f0;
  color: #333;
}

.contacts-list li:hover    { background: #e8f0fe; }
.contacts-list li.selected { background: #c8d8f8; font-weight: bold; }

.btn {
  border: 2px solid #666;
  background: #eee;
  font-family: 'Courier New', Courier, monospace;
  font-size: 13px;
  padding: 5px 14px;
  cursor: pointer;
  color: #222;
  border-bottom-width: 3px;
  border-right-width: 3px;
  transition: background 0.1s;
}
.btn:hover  { background: #ddd; }
.btn:active { background: #ccc; }

.btn-delete { border-color: #b44; color: #933; }
.btn-delete:hover { background: #fdecea; }

.btn-save { border-color: #3a6; color: #2a5; }
.btn-save:hover { background: #eaf6ec; }

.fields-table {
  width: 100%;
  border-collapse: collapse;
}

.fields-table td {
  padding: 5px 4px;
  vertical-align: top;
}

.label-cell {
  text-align: right;
  font-size: 13px;
  color: #444;
  white-space: nowrap;
  padding-right: 8px;
  padding-top: 7px;
  width: 70px;
}

.fields-table input,
.fields-table textarea {
  width: 100%;
  border: 1px solid #999;
  background: white;
  font-family: 'Courier New', Courier, monospace;
  font-size: 13px;
  padding: 4px 6px;
  color: #222;
  outline: none;
}

.fields-table input:focus,
.fields-table textarea:focus {
  border-color: #4a6fa5;
  box-shadow: 0 0 0 2px rgba(74,111,165,0.2);
}

.fields-table textarea {
  resize: vertical;
  height: 56px;
}

.status-msg {
  font-size: 12px;
  color: #3a7;
  height: 16px;
  text-align: right;
  padding-right: 4px;
  margin-top: 6px;
}

.action-row {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
  padding-top: 4px;
  padding-right: 4px;
}
</style>