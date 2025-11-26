# Concesionaria AutoVentas

Este proyecto es una aplicación web desarrollada con Django para la gestión de una concesionaria de automóviles.

## Requisitos previos

- Python 3.10 o superior
- pip
- Git (opcional, para clonar el repositorio)

## Instalación y ejecución local

1. **Clona el repositorio (opcional):**
   ```bash
   git clone <URL_DEL_REPOSITORIO>
   cd M7_Evaluación de modulo
   ```

2. **Crea y activa un entorno virtual:**
   ```powershell
   python -m venv env
   .\env\Scripts\Activate.ps1
   ```
   O en CMD:
   ```cmd
   .\env\Scripts\activate.bat
   ```

3. **Instala las dependencias:**
   ```bash
   pip install -r requirements.txt
   ```
   Si no tienes un archivo `requirements.txt`, instala manualmente:
   ```bash
   pip install django pillow psycopg2
   ```

4. **Aplica las migraciones:**
   ```powershell
   cd concesionaria
   python manage.py migrate
   ```

5. **Crea un superusuario (opcional, para acceder al admin):**
   ```powershell
   python manage.py createsuperuser
   ```

6. **Ejecuta el servidor de desarrollo:**
   ```powershell
   python manage.py runserver
   ```

7. **Accede a la aplicación:**
   Abre tu navegador y ve a: [http://127.0.0.1:8000/](http://127.0.0.1:8000/)

## Estructura principal del proyecto

- `concesionaria/` - Proyecto Django principal
- `autos/` - Aplicación para gestión de automóviles
- `login/` - Aplicación para autenticación y administración de usuarios
- `static/` y `media/` - Archivos estáticos y multimedia

## Notas
- Si necesitas poblar la base de datos con datos de ejemplo, revisa si existe un script como `poblar_atributos.py` en la app `autos`.
- Para cualquier duda, revisa la documentación de Django: https://docs.djangoproject.com/

---

¡Listo! Ahora puedes trabajar y probar la aplicación localmente.

1. Explicar cómo Django se integra con diferentes sistemas de bases de datos, como SQLite, PostgreSQL o MySQL.

   Django soporta varios motores de base de datos a través de backends específicos incluidos en su núcleo:

   SQLite (django.db.backends.sqlite3):
   Es el motor por defecto. No requiere configuración adicional ni servidor externo. Perfecto para desarrollo, pruebas o pequeñas aplicaciones.

   PostgreSQL (django.db.backends.postgresql):
   Es uno de los más recomendados por Django. Permite aprovechar funcionalidades avanzadas como campos JSON, búsquedas full-text, índices GIN, operaciones geoespaciales (junto a PostGIS), etc.

   MySQL/MariaDB (django.db.backends.mysql):
   Compatible a través del backend oficial. Adecuado para proyectos donde ya se utilice este motor o para entornos que requieran alta disponibilidad.

   Oracle (django.db.backends.oracle):
   Django también ofrece un backend para este motor, usado principalmente en entornos corporativos.

   Integración técnica:
   En el archivo settings.py, la configuración sigue un formato unificado:

   DATABASES = {
      'default': {
         'ENGINE': 'django.db.backends.postgresql',  # o mysql, sqlite3, oracle
         'NAME': 'nombre_bd',
         'USER': 'usuario',
         'PASSWORD': 'password',
         'HOST': 'localhost',
         'PORT': '5432',
      }
   }

   Django se comunica con cada motor usando librerías específicas (por ejemplo, psycopg2 para PostgreSQL o mysqlclient para MySQL), pero el desarrollador sigue usando las mismas herramientas: modelos, queries y migraciones.

2. Describir cómo Django maneja las conexiones y operaciones con la base de datos a través de su ORM.

   Django gestiona las conexiones y operaciones utilizando su ORM, el cual provee una interfaz de alto nivel para interactuar con la base de datos.

   a. Conexiones a la base de datos

      Django mantiene un pool simple de conexiones, abriendo y cerrando conexiones según la necesidad.

      Usa la configuración del archivo settings.py para establecer los parámetros de conexión.

      Cada hilo o request puede manejar una conexión independiente.

      Django cierra automáticamente las conexiones inactivas para optimizar el rendimiento.

   b. Operaciones mediante el ORM
      El ORM transforma operaciones de objetos Python en sentencias SQL. Ejemplos:

      Crear registros:
      user = Usuario(nombre="Matías", edad=24)
      user.save()

      Consultar:
      usuarios = Usuario.objects.filter(edad__gte=18)

      Actualizar:
      Usuario.objects.filter(id=1).update(nombre="Nuevo nombre")

      Eliminar:
      Usuario.objects.get(id=1).delete()

   c. Ventajas del ORM de Django
      - Evita escribir SQL directamente.
      - Maneja relaciones (OneToOne, ManyToMany, ForeignKey) de forma sencilla.
      - Genera consultas optimizadas automáticamente.
      - Permite trabajar con QuerySets, los cuales son evaluados de forma diferida para mayor eficiencia.
      - Facilita el mantenimiento y la escalabilidad.

3. Identificar y explicar el propósito de aplicaciones preinstaladas en Django, como django.contrib.admin, django.contrib.auth, django.contrib.sessions, entre otras.

   Django incluye varias aplicaciones dentro del paquete django.contrib que facilitan tareas comunes en el desarrollo web. Estas aplicaciones vienen listas para usar y cubren necesidades fundamentales como autenticación, administración, manejo de sesiones, permisos, mensajes y más.

   A continuación se identifican y explican las más importantes:

   1. django.contrib.admin – Panel de administración
      Propósito: Proporciona un panel administrativo completo, generado automáticamente, para gestionar modelos y datos del proyecto.

      Funciones principales:
      - Permite crear, editar y eliminar registros sin escribir una sola línea de código de interfaz.
      - Se integra con el sistema de autenticación y permisos.
      - Permite personalizar formularios, listas, filtros y campos visibles en la interfaz.
      - Es ideal para uso interno o prototipos.

   2. django.contrib.auth – Sistema de autenticación y permisos
      Propósito:Gestiona la autenticación de usuarios, permisos, contraseñas y grupos.

      Funciones principales:
      - Inicio y cierre de sesión.
      - Creación y manejo de usuarios.
      - Validación segura de contraseñas.
      - Gestión de permisos por usuario o por grupo.
      - Modelos predefinidos para User, Group y Permission.
      - Integración nativa con el admin.

      Es una de las aplicaciones más importantes, ya que aporta seguridad y control de acceso.

   3. django.contrib.sessions – Manejo de sesiones
      Propósito: Permite almacenar datos específicos del usuario entre peticiones HTTP mediante sesiones.

      Funciones principales:
      - Permite recordar información del usuario sin necesidad de almacenarla en cookies inseguras.
      - Puede usar distintos backends: base de datos, caché, archivos o cookies firmadas.
      - Es fundamental para funciones como carrito de compras, paneles de usuario, procesos paso a paso, etc.

   4. django.contrib.messages – Sistema de notificaciones
      Propósito: Permite manejar mensajes temporales que se muestran al usuario después de ciertas acciones.

      Funciones principales:
      - Mostrar mensajes de éxito, error, advertencia o información.
      - Integración con el admin y con plantillas mediante message tags.
      - Se usa frecuentemente en formularios (ej.: “Usuario creado con éxito”).

   5. django.contrib.staticfiles – Gestión de archivos estáticos
      Propósito: Facilita el manejo centralizado de archivos estáticos (CSS, JS, imágenes).

      Funciones principales:
      - Recopilar estáticos con collectstatic.
      - Servir archivos en desarrollo sin configuración extra.
      - Integración con templates mediante tag {% static %}.
      - Es crucial en cualquier proyecto con frontend.

   6. django.contrib.contenttypes – Tipos de contenido y permisos
      Propósito: Mantiene un registro de todos los modelos instalados y permite crear relaciones genéricas.

      Funciones principales:
      - Permitir permisos basados en modelos.
      - Relacionar modelos de forma genérica (ej. comentarios aplicados a varios modelos).
      - Lo utiliza internamente el sistema de permisos del auth.

   7. django.contrib.humanize – Filtros de presentación más amigable
      Propósito: Proporciona filtros útiles para mostrar datos de forma más “humana”.

      Ejemplos:
      - intcomma: convierte 10000 en “10,000”.
      - naturaltime: “hace 3 horas”.
      - apnumber: convierte 3 en “three”.
      - Ideal para mejorar interfaces.

   8. Otros paquetes preinstalados importantes
      django.contrib.sites: Permite asociar el proyecto a múltiples dominios.

      - Utilizado en aplicaciones como sesiones o autenticación en configuraciones multi-sitio.

      django.contrib.flatpages: Gestión de páginas estáticas desde el admin.

      django.contrib.redirects: Permite configurar redirecciones desde el panel admin.

      - Útil en SEO o migración de sitios.

Consultas en el ORM
1. Obtener todos los vehículos disponibles de la marca "Toyota"
>>> from autos.models import Vehiculo
>>> vehiculos_toyota = Vehiculo.objects.filter(marca__nombre="Toyota", disponible=True)
>>> for v in vehiculos_toyota:
...     print(v)
... 
Toyota Corolla (2024)

2. Excluir vehículos con menos de 4 puertas y mostrar solo los que están disponibles
>>> vehiculos_mas_de_4_puertas = Vehiculo.objects.exclude(num_puertas__lt=4).filter(disponible=True)
>>> for v in vehiculos_mas_de_4_puertas:
...     print(v)
...
Mazda CX-5 (2023)
Hyundai Tucson (2024)
Tesla Model 3 (2024)
Chevrolet Silverado 1500 (2023)
Mercedes-Benz Clase E 300 (2024)
Honda CR-V (2023)
BMW Serie 3 320i (2024)
Toyota Corolla (2024)

3. Obtener un vehículo específico por modelo y año (pero usando filter y first para evitar errores si hay más de uno o ninguno):
>>> vehiculo = Vehiculo.objects.filter(modelo="Corolla", anio=2020).first()
>>> if vehiculo:
...     print(vehiculo)
... else:
...     print("No existe ese vehículo.")
...
No existe ese vehículo.

4. Contar cuántos vehículos hay por cada marca (solo los disponibles), mostrando solo las marcas con al menos un vehículo disponible:
>>> from autos.models import Marca
>>> from django.db.models import Count, Q
>>>
>>> marcas_con_cantidad = Marca.objects.annotate(
...     total=Count('vehiculos', filter=Q(vehiculos__disponible=True))
... ).filter(total__gt=0)
>>>
>>> for marca in marcas_con_cantidad:
...     print(marca.nombre, marca.total)
...
Honda 1
Mercedes-Benz 1
Mazda 1
Chevrolet 1
Ford 1
Toyota 1
Hyundai 1
Tesla 1
BMW 1
