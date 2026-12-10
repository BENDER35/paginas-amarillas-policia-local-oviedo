# Oviedo Lege Zerrenda Bilaketa Script

## Deskribapen Saita
Honek Oviedo Local Polizearen Kontaktuen Data eta Azken Orrialde Erabakiaren bilatu eta amaitzeko scripta da. Ordezketarako dos alike dago:

### .NET Windows Versiona
- Teknologia: C# .NET
- Plataforma: Windows
- Erakustea: `dotnet run` edo kompilatutako Windows aplikazioa

### Java Linux Versiona
- Teknologia: Java
- Plataforma: Linux/Mac
- Sarritasun: Java 21 edo diguetartea

## Egiaztapenak
- Oficialako Oviedo Local Polize webgatik bilbai
- Direkzioa, telefonoa, mail eta ordua aztertzea
- Azken orrialdeko gaztelerako osobaak bilatu (inspektoreak, officers)
- Bilbao-bilbeltik bilbidea erabiliz bilbai
- emaitzak JSON formatuan gordetzeko

## Paso eta Hasieraketapen

### .NET Windows Versiona
1. .NET 10-a irteera MUSTARITZATZAT
2. Erakustea: `dotnet run` edo kompilatutako Windows aplikazioa indize
3. emaitzaak `contacto_policia_oviedo.json` batean gordetzeko

### Java Linux Versiona
1. Java 21-a irteera MUSTARITZATZAT
2. `mvn exec:java`-run edo kompilatutako JAR aplikazioa indize
3. emaitzaak `contacto_policia_oviedo.json` batean gordetzeko

## Oviedo Local Polize Kontakto Data
- **Telefono Lospertua**: +34 985 113 477
- **Mail**: —
- **Dirua**: Edificio de Seguridad Ciudadana, Calle Camino Rubín 39, Oviedo
- **Ordua**: Lunes a viernes de 9:00 a 14:00 (julio a septiembre: 9:00 a 13:30) para Secretaría/Registro y Negociado de Sanciones; Atestados y Grúa: 24 horas
- **Izena duten erreferentziazko pertsonak**: iturri ofizialean ez dago argitaraturik (asmatutako daturik gabe).
- **Fuente**: https://www.oviedo.es/vive/seguridad-ciudadana/policia-local

## Script Emaitza
Scripta `contacto_policia_oviedo.json` izeneko fitxategia sortzen du hau denez array:
```json
{
  "source": "Dataren URL edo buruz",
  "address": "Polizearen hutsik dirua",
  "phone": "Zenezko zenbakia",
  "email": "Mail kantitatea",
  "schedule": "Aldarapen orduak",
  "references": [
    {"name": "Izena", "role": "Tasamena", "phone": "Zenbaki telefonoa"}
  ]
}
```

## Limitazioak
- Ofizial web-gileen aldaketak posibleak dira
- Script fallback data izateko inkluye funtseya
- Ofizial buruz informazioak verifikatu sasi