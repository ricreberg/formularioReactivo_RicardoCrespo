# Actividad 7 · Formularios reactivos y basados en plantilla

Práctica de Desarrollo de Interfaces (2.º DAM).

- **Autor:** Ricardo Crespo
- **Repositorio:** formularioReactivo_RicardoCrespo
- **Rama de trabajo:** desarrollo

## Aplicación publicada

https://formulario-reactivo-ricardo-crespo.vercel.app

## Objetivo

Comparar los dos modelos de formularios de Angular utilizando
los mismos campos y validaciones en una aplicación Ionic.

## Funcionamiento

- Registro (/registro): formulario reactivo con FormBuilder y FormGroup.
- Driven (/driven): formulario basado en plantilla con ngModel y NgForm.
- Validación de nombre, correo electrónico, contraseña y fecha de nacimiento.
- Envío simulado con indicador de carga y alerta de confirmación.
- Cifrado AES-GCM del campo de contraseña mostrado en consola.
- Descarga del justificante del último envío con jsPDF.
- Alternancia entre tema claro y oscuro.

La práctica funciona en el navegador. Utiliza datos de prueba, ya que el
justificante incluye los datos originales introducidos en el formulario.

## Estructura

- src/app/registro/: formulario reactivo.
- src/app/driven/: formulario basado en plantilla y directiva de fecha no futura.
- src/app/app.routes.ts: rutas de ambas páginas.

## Tecnologías

Ionic 9, Angular 22, TypeScript, SCSS, Web Crypto y jsPDF.

## Ejecución local

Requisitos: Node.js y npm.

```bash
npm ci
npm start
```

Abre la dirección indicada por la terminal y visita /registro o /driven
para comparar ambos formularios.

## Compilación

```bash
npm run build
```
