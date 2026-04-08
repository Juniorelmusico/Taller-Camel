# Taller Apache Camel

Este proyecto contiene una instalación de **Apache Camel 4.14.1** junto con un proyecto de demostración que implementa un sistema de transferencia y transformación de archivos.

## 📋 Descripción General

Apache Camel es un framework de integración basado en patrones que permite conectar diferentes sistemas y aplicaciones a través de rutas declarativas. Este taller incluye el código fuente completo de Apache Camel y ejemplos prácticos de uso.

## 📁 Estructura del Proyecto

```
├── apache-camel/              # Componentes principales de Apache Camel
├── archetypes/                # Arquetipos Maven para crear nuevos proyectos Camel
├── camel-file-demo/           # Proyecto de demostración de transferencia de archivos
├── input/                     # Carpeta de entrada para procesamiento
├── output/                    # Carpeta de salida de archivos procesados
├── archived/                  # Carpeta de archivos archivados
└── pom.xml                    # Configuración Maven principal
```

## 🚀 Proyecto Demo: Camel File Demo

### Descripción
El proyecto `camel-file-demo` implementa un sistema de transferencia de archivos e integración de datos utilizando rutas Camel. Procesa archivos CSV desde una carpeta de entrada y los transforma según reglas específicas.

### Características

- **Monitoreo de carpetas**: Supervisa continuamente la carpeta `input/` buscando nuevos archivos
- **Filtrado**: Procesa únicamente archivos con extensión `.csv`
- **Transformación**: Convierte el contenido de los archivos a mayúsculas
- **Distribución**: Envía los archivos transformados a múltiples destinos:
  - Carpeta `output/`: Copia procesada del archivo
  - Carpeta `archived/`: Archivo archivado con timestamp `YYYYMMDD-HHmmss`
- **Logging**: Registra la fecha y hora de procesamiento de cada archivo
- **Idempotencia**: Evita procesar el mismo archivo múltiples veces

### Tecnología Utilizada

- **Java 17**
- **Apache Camel 4.14.1**
- **Maven** para gestión de dependencias y construcción
- **Log4j 2.23.1** para logging

### Dependencias Principales

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-core</artifactId>
</dependency>
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-file</artifactId>
</dependency>
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-main</artifactId>
</dependency>
```

## 🔧 Compilación y Ejecución

### Requisitos Previos

- Java 17 o superior
- Maven 3.6+

### Compilar el Proyecto

```bash
cd camel-file-demo
mvn clean compile
```

### Ejecutar el Proyecto

```bash
mvn exec:java -Dexec.mainClass="com.example.FileTransferRoute"
```

O compilar y ejecutar directamente:

```bash
mvn clean package
java -cp target/camel-file-demo-1.0.0.jar:target/dependency/* com.example.FileTransferRoute
```

## 📊 Flujo de Procesamiento

```
Carpeta Input
     ↓
Monitor Camel
     ↓
¿Es archivo .csv?
     ├─ No → Ignorar
     └─ Sí ↓
        Convertir a String
           ↓
        Transformar a MAYÚSCULAS
           ↓
        Multicast
           ├─→ Output (archivo procesado)
           └─→ Archived (archivo con timestamp)
           ↓
        Registrar en log
```

## 📝 Ejemplo de Uso

1. Coloca un archivo CSV en la carpeta `input/`:
   ```
   input/ventas.csv
   ```

2. El sistema automáticamente:
   - Lee el archivo
   - Convierte el contenido a mayúsculas
   - Copia el resultado a `output/ventas.csv`
   - Archiva el original en `archived/ventas-20240408-143522.csv`
   - Registra: `[2024-04-08 14:35:22] Procesando archivo: ventas.csv`

## 📚 Documentación Adicional

- [Apache Camel Official Documentation](https://camel.apache.org/docs/)
- [Camel File Component](https://camel.apache.org/components/4.14.x/file-component.html)
- [Camel Route Builder](https://camel.apache.org/manual/route-builder.html)

## 📄 Licencia

Este proyecto está bajo la **Apache License 2.0**. Consulta el archivo [LICENSE.txt](LICENSE.txt) para más detalles.

## 👥 Contacto y Soporte

Para más información sobre Apache Camel, visita:
- 🌐 Sitio web: https://camel.apache.org
- 📧 Listas de correo: https://camel.apache.org/community/mailing-list/
- 💬 Foro: https://stackoverflow.com/questions/tagged/apache-camel

---

**Versión**: Camel 4.14.1  
**Última actualización**: Abril 2024
