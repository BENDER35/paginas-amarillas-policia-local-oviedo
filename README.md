# Script de Búsqueda de Datos de Contacto - Policía Local de Oviedo

## Descripción
Este script busca y recupera los datos de contacto y las personas de referencia de la Policía Local de Oviedo. Está disponible en dos versiones:

### Versión Windows (.NET)
- Tecnología: C# .NET
- Plataforma: Windows
- Ejecutable: `dotnet run` o compilado como aplicación Windows

### Versión Linux (Java)
- Tecnología: Java
- Plataforma: Linux/Mac
- Requisito: Java 21 o superior

## Funcionalidades
- Búsqueda en la página oficial de la Policía Local de Oviedo
- Extracción de dirección, teléfono, email y horario
- Búsqueda de personas de referencia (inspectores, oficiales)
- Búsqueda alternativa usando motores de búsqueda
- Guardado de resultados en formato JSON

## Instalación y Uso

### Versión Windows (.NET)
1. Asegúrate de tener .NET 10 instalado
2. Ejecuta: `dotnet run` o ejecuta el archivo compilado
3. Los resultados se guardarán en `contacto_policia_oviedo.json`

### Versión Linux (Java)
1. Asegúrate de tener Java 21 instalado
2. Ejecuta: `mvn exec:java` o ejecuta el JAR compilado
3. Los resultados se guardarán en `contacto_policia_oviedo.json`

## Datos de Contacto de la Policía Local de Oviedo
- **Teléfono principal**: +34 985 113 477
- **Email**: —
- **Dirección**: Edificio de Seguridad Ciudadana, Calle Camino Rubín 39, Oviedo
- **Horario**: Lunes a viernes de 9:00 a 14:00 (julio a septiembre: 9:00 a 13:30) para Secretaría/Registro y Negociado de Sanciones; Atestados y Grúa: 24 horas
- **Personas de referencia con nombre**: ninguna publicada en la fuente oficial consultada (sin datos inventados).
- **Fuente**: https://www.oviedo.es/vive/seguridad-ciudadana/policia-local

## Salida del Script
El script genera un archivo `contacto_policia_oviedo.json` con la estructura:
```json
{
  "source": "URL o origen de los datos",
  "address": "Dirección de la policía",
  "phone": "Número de teléfono",
  "email": "Dirección de email",
  "schedule": "Horario de atención",
  "references": [
    {"name": "Nombre", "role": "Rol", "phone": "Teléfono"}
  ]
}
```

## Limitaciones
- La página web oficial puede tener cambios en su estructura
- El script incluye como respaldo los datos verificados publicados en la fuente oficial (sin datos inventados)
- Se recomienda verificar la información con fuentes oficiales

## Pruebas

```bash
./probar-todo.sh            # datos + Java + .NET (local y GitHub Actions)
./probar-todo.sh datos-java # datos + Java (GitLab CI, sin .NET)
```

## Espejo GitHub ⇄ GitLab y descargas

- GitHub: https://github.com/BENDER35/paginas-amarillas-policia-local-oviedo
- GitLab: https://gitlab.com/BENDER_5000/paginas-amarillas-policia-local-oviedo
- Espejo bidireccional, secretos y verificación: [docs/MIRROR.md](docs/MIRROR.md)
- ZIP de cada versión en las releases de GitHub (`paginas-amarillas-policia-local-oviedo-vX.Y.Z.zip`): jar de Java, .exe de Windows, datos y docs en 4 idiomas.
