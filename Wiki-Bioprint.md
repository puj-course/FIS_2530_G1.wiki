
# Organigrama
<img width="1024" height="768" alt="organigrama bioprint" src="https://github.com/user-attachments/assets/64b4ac81-ce94-47fb-91ed-3769e92e61cb" />

# Modelo canvas
## Segmentos de mercado
¿Quiénes son nuestros clientes?
Personas conscientes del medio ambiente, estudiantes, profesionales, empresas pequeñas con responsabilidad social.

¿Qué segmentos hay?
Jóvenes interesados en sostenibilidad, usuarios de apps de salud y bienestar, ciudadanos urbanos, educadores ambientales.

¿Cuáles son sus necesidades?
Conocer su impacto ambiental, recibir consejos prácticos, mejorar hábitos de consumo.
## Propuesta de valor
¿Qué problema resolvemos?
Falta de conocimiento sobre la huella de carbono personal y cómo reducirla.

¿Cómo satisfacemos sus necesidades?
Con una app fácil de usar que calcula automáticamente la huella y da tips personalizados.

¿Por qué nos eligen?
Por la simplicidad, utilidad, enfoque educativo y compromiso ambiental.
## Relación con el cliente
¿Cómo nos comunicamos con ellos?
Soporte dentro de la app, correos con tips, notificaciones push, comunidad en redes sociales.
## Canales
¿Cómo llega el producto al cliente?
A través de tiendas de apps (Google Play, App Store), redes sociales, y colaboraciones con escuelas y ONGs.
## Fuentes de ingresos
¿De dónde vienen los ingresos?

Versión premium (más funciones, historial, consejos personalizados).

Publicidad de productos eco-friendly.

Colaboraciones con ONGs o empresas sostenibles.

Venta de reportes personalizados a instituciones educativas.
## Actividades clave
¿Qué debemos hacer?

Programar y actualizar la app.

Validar los cálculos de huella.

Crear contenido de tips sostenibles.

Difundir y posicionar la app.
## Recursos clave
¿Qué necesitamos?

Equipo de desarrollo (programadores, UX/UI).

Base de datos sobre huella de carbono.

Servidores y almacenamiento en la nube.

Expertos en sostenibilidad.
## Socios clave
¿Qué colaboradores son esenciales?

ONGs ambientales (para validar contenido).

Escuelas o universidades (para promover la app).

Influencers verdes.

Plataformas tecnológicas (para hosting y distribución).
## Estructuras de cosas
¿Cuáles son los costes?

Desarrollo y mantenimiento de la app.

Marketing y publicidad.

Servidores y almacenamiento.

Sueldos del equipo.

Licencias de software o datos.
# Casos de Uso
<img width="1833" height="767" alt="Captura de pantalla 2025-08-25 185219" src="https://github.com/user-attachments/assets/66d8c1dc-9481-4ace-a40e-1d581164e149" />

### Caso de Uso General
### Actores:
* Usuario: Registra sus actividades y consulta su huella de carbono.
* Administrador: Configura y actualiza los factores de emisión.
### Descripción:
La plataforma permite a los usuarios registrar actividades diarias (transporte, energía, consumo, etc.) y obtener su huella de carbono. El administrador asegura la precisión de los cálculos actualizando los factores de emisión.
Precondiciones:
El usuario o administrador debe estar registrado.
Deben existir factores de emisión configurados por el administrador.
### Flujo Normal:
El actor (usuario o administrador) inicia sesión.
Si es usuario, puede:
> 2.1.  Acceder a la sección de registro de actividades.

> 2.2. Ingresar datos de transporte, energía, consumo, etc.

> 2.3. El sistema valida los datos y calcula la huella de carbono.

Si es administrador, puede:

> 3.1. Acceder a la sección de configuración.

> 3.2. Seleccionar el factor de emisión a modificar.

> 3.3. Ingresar y guardar los cambios.

> 3.4. El sistema actualiza la base de factores.

### Postcondiciones:
Los usuarios pueden visualizar su huella de carbono actualizada.
Los cálculos reflejan los factores de emisión más recientes.
### Flujos Alternativos:
> A1. Si el usuario ingresa datos incompletos → el sistema solicita completarlos.

> A2. Si el administrador ingresa un valor inválido → el sistema rechaza y pide uno válido.

> A3. Si no se guarda un cambio → el sistema alerta sobre cambios no aplicados.

> A4. Si hay falla de conexión → el sistema guarda en caché y sincroniza después.
### Requisitos no funcionales:
1. Rendimiento
* El sistema debe calcular la huella de carbono de un usuario en menos de 2 segundos después de ingresar los datos.
2. Usabilidad
* La interfaz debe ser intuitiva, permitiendo que cualquier persona sin mayores conocimientos tecnológicos pueda usarla.
* Los resultados deben presentarse en unidades fáciles de entender (ej.: kg CO2, litros, kWh o equivalencias como árboles plantados).
3. Confiabilidad y precisión
* Los cálculos deben basarse en fuentes confiables (IPCC, ONU, ministerios).
* El sistema debe manejar errores de ingreso de manera clara.
4. Seguridad
* Solo los administradores deben tener el permiso para editar factores de cálculo y acceder a la base de datos.
5. Escalabilidad
* La aplicación debe soportar al menos a 1000 usuarios simultáneos sin pérdida de rendimiento
6. Mantenibilidad
* El código debe estar documentado en sus clases y funciones
* Se deben realizar pruebas unitarias para cada módulo antes de integrarlo
* Debe permitir actualizaciones de factores de emisión sin modificar la lógica
