**Control Financiero - Aplicación móvil (Android)**
Aplicación móvil desarrollada en Android Studio (Java) para gestionar gastos, ingresos, presupuestos y visualizar un resumen mensual con gráficos.
El proyecto se coneceta a un backend hecho en FastAPI mediante servicios REST.

**********************************************************************************************

****Características principales****
**Login por PIN**
- Validación contra el backend
- Opción para usar huella digital (mock)

**Registrar Moviemientos**
- Gasto o ingreso
- Categorías disponibles
- Selección de fecha
- Envío al backend vía POST
- Validaciones completas

**Dashboard Inicial**
- Trae el resumen desde el backend
- Muestra:
  - Total de ingresos
  - Total de gastos
  - Saldo disponible
- Gráfico de pastel mostrando distribución por categorías

**Presupuesto**
- Consulta al backend
- Muestra presupuestos por categoría

**Resumen mensual**
- Resumen del mes
- Opción para compartir reporte

**********************************************************************************************

****Tecnologías utilizadas****
- Android Studio (Java)
- MPAndroidChart (gráfico circular)
- FastAPI (backend)
- SQLite (base de datos backend)
- REST API + JSON
- Material Design Components

**********************************************************************************************

****Conexión al backend****
la app se conecta usando IP interna del emulador:
http://10.0.2.2:8000

Endpoints usados:

| Función              | Método | Ruta         |
| -------------------- | ------ | ------------ |
| Login de usuario     | POST   | /login       |
| Registrar movimiento | POST   | /movimiento  |
| Obtener dashboard    | GET    | /resumen     |
| Obtener presupuesto  | GET    | /presupuesto |

**********************************************************************************************

****Mockups y pantallas****
Incluye todas las pantallas requeridas:
- Login con PIN
- BiometricActivity
- DashboardActivity
- RegistrarMovimientoActivity
- PresupuestoActivity
- ResumenMensualActivity

**********************************************************************************************

****Notas para docente****
Este repositorio forma parte del proyecto de aplicaciones móviles de SISE.
El backend se encuentra en un repositorio separado, según intrucción del docente.
