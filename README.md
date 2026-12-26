# Graphify en Google Antigravity

Guía rápida para registrar tu cuenta de Graphify y usar sus herramientas desde el agente de Antigravity.

## 1. Registrar Graphify y conectar un repositorio

1. Abre [app.graphify.com](https://app.graphify.com) y crea tu cuenta o inicia sesión.
2. Conecta desde Graphify el repositorio de GitHub que quieras consultar y autoriza el acceso solicitado.
3. Espera a que termine la indexación. El repositorio `PErsonal` está vacío por ahora; Graphify necesita un repositorio con código o documentación para generar contexto útil.

## 2. Instalar Graphify en Antigravity

En Antigravity, abre **Customizations → Marketplace**, busca **Graphify** y selecciona **Add**. También puedes instalarlo desde una terminal:

```sh
agy plugin install graphify@antigravity-plugins-partners
```

Si usas Antigravity CLI, ejecuta:

```text
/plugin install graphify@antigravity-plugins-partners
```

Instálalo desde una sola de esas opciones. La [documentación oficial](https://docs.graphify.com/integrations/antigravity) tiene los pasos actualizados.

## 3. Autorizar la conexión y usar el agente

La primera vez que el plugin se conecte al servidor MCP de Graphify, Antigravity abrirá el inicio de sesión en el navegador. Inicia sesión en Graphify, aprueba el acceso y vuelve a Antigravity. No necesitas crear ni copiar una API key.

Prueba con instrucciones como:

- «Lista mis repositorios de Graphify y usa `NOMBRE_DEL_REPO` para explicar cómo funciona la autenticación.»
- «Busca quién llama a `NOMBRE_DEL_SIMBOLO` y cita los archivos relevantes.»
- «¿Qué archivos y pruebas podrían verse afectados si cambio `RUTA/ARCHIVO`?»

## Privacidad y alcance

El plugin consulta el servicio MCP alojado por Graphify usando tu cuenta y los permisos de tu espacio de trabajo. El contexto de código devuelto queda disponible para el agente de Antigravity. Conecta solo repositorios que tengas autorización para usar y no incluyas secretos en las consultas. Graphify analiza una instantánea indexada, que puede no incluir los cambios locales sin confirmar.

## Ayuda

- [Graphify](https://graphify.com)
- [Integración oficial con Antigravity](https://docs.graphify.com/integrations/antigravity)
- [Plugin oficial de Graphify para Antigravity](https://github.com/Graphify-Labs/graphify-antigravity)
