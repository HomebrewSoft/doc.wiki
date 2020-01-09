# Documentación Interna

## Herramientas

### Scripts

| Nombre | Descripción | Sintáxis |
| :--- | :--- | :--- |
| *odoo-up* | Inicia los contenedores del proyecto y retorna la IP del contenedor web | `odoo-up [nombre_del_proyecto]` |
| *odoo-new* | Crea una nueva carpeta para el proyecto y los contenedores necesarios | `odoo-new [nombre_del_proyecto] [version_de_odoo]` |
| *odoo-down* | Detiene los contenedores y los elimina | `odoo-down [nombre_del_proyecto]` |
| *odoo-rm* | Elimina los contenedores y la carpeta del proyecto | `odoo-rm [nombre_del_proyecto]` |
| *odoo-attach* | Abre una terminal en el contenedor web del proyecto | `odoo-attach [nombre_del_proyecto]` |
| *odoo-exec* | Ejecuta una instancia de odoo en el puerto 8070 en modo interactivo | `odoo-exec [nombre_del_proyecto]` |
| *odoo-restart* | Ejecuta `odoo-stop` y `odoo-up` | `odoo-restart [nombre_del_proyecto]` |
| *odoo-stop* | Detiene los contenedores web y database | `odoo-stop [nombre_del_proyecto]` |

## Tutorial creación de módulos

## Tutorial creación de instancias

### Instancias locales

### Instancias remotas

## Flujo de Proyecto

### 1. Desarrollo
### 2. Pruebas Unitarias
### 3. Commit y Push

## Estructura general de un proyecto

## Errores comunes y sus soluciones