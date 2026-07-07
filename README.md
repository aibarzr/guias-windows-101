# Guías Windows 101

Repositorio de guías prácticas para configurar y usar Windows 11 en un entorno de trabajo real.

El objetivo es reunir documentación sencilla, paso a paso y en español para personas que ya saben usar un ordenador, pero necesitan moverse con comodidad en Windows 11, especialmente si vienen de macOS o tienen que trabajar con carpetas compartidas, unidades de red y un NAS.

Estas guías están pensadas tanto para usuarios finales como para soporte técnico: explican qué hacer, por qué se hace y qué revisar cuando algo falla.

## Documentos disponibles

| Documento | Para qué sirve |
|---|---|
| [Windows 11 para trabajar viniendo de macOS](windows-11-working-guide-form-mac-users.md) | Guía principal para adaptarse a Windows 11 desde macOS. Cubre equivalencias Mac/Windows, atajos básicos, uso del Explorador de archivos, extensiones, archivos locales, NAS, OneDrive, capturas de pantalla, pantallas externas, PowerToys y problemas comunes. |
| [Mapear una unidad de red de un NAS QNAP en Windows 11 Pro](qnap_windows11_network_drive_guide.md) | Procedimiento específico para conectar una carpeta compartida de un NAS QNAP como unidad de red en Windows 11. Incluye requisitos previos, comprobaciones en QNAP, mapeo desde el Explorador, uso de Qfinder Pro, comando `net use`, configuración recomendada y resolución de errores habituales. |

## Orden recomendado

1. Empieza por la guía general de [Windows 11 para trabajar viniendo de macOS](windows-11-working-guide-form-mac-users.md) si necesitas entender el flujo de trabajo básico de Windows.
2. Usa la guía de [NAS QNAP y unidad de red](qnap_windows11_network_drive_guide.md) cuando tengas que conectar una carpeta compartida como una unidad tipo `Z:`.

## Temas cubiertos

- Diferencias prácticas entre macOS y Windows 11.
- Atajos esenciales de teclado.
- Configuración útil del Explorador de archivos.
- Gestión de archivos locales, Descargas, OneDrive y NAS.
- Uso de unidades de red en Windows.
- Capturas de pantalla y organización de ventanas.
- Configuración básica de Microsoft PowerToys.
- Diagnóstico de problemas frecuentes.
- Conexión de carpetas compartidas de QNAP mediante SMB.

## Estructura del repositorio

```text
.
├── README.md
├── windows-11-working-guide-form-mac-users.md
└── qnap_windows11_network_drive_guide.md
```

## Convenciones

Los ejemplos usan valores ficticios que deben adaptarse a cada instalación:

- `Z:` como letra habitual para una unidad de red.
- `192.168.1.50` como ejemplo de IP de un NAS.
- `QNAP-OFICINA` como ejemplo de nombre de NAS.
- `Documentos` como ejemplo de carpeta compartida.

Antes de aplicar una guía en un equipo real, sustituye esos valores por los datos correctos de la red, del usuario y del NAS correspondiente.
