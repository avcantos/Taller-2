# Sistema de Transmisión de Clases

Proyecto desarrollado en Java que simula una plataforma de clases en vivo con soporte para chat, asistencia y notificaciones.

---

## 1. Tabla de Identificación de Paradigmas

Clases → OOP Usuario, Mensaje, Transmision → Usuario.java, Mensaje.java, Transmision.java 
Encapsulan datos y comportamiento mediante atributos privados y métodos públicos.
Interfaz → Orientado a Eventos TransmisionListener y sus implementaciones → TransmisionListener.java, ChatComponent.java, AttendanceComponent.java, NotificationComponent.java 
Define un contrato de suscripción y notificación: los listeners reaccionan a eventos (patrón Observer).
Método main  → Estructurado  → Main.java
Ejecuta una secuencia lineal de instrucciones para coordinar el flujo del programa.
Métodos estáticos de StatsService → StatsService.java → Estructurado / Procedural
Funcionan como utilidades independientes, sin depender del estado de un objeto.
Streams y lambdas (stream(), filter(), map(), forEach()) → Main.java, StatsService.java → Funcional
Permiten transformar y procesar colecciones usando funciones y expresiones lambda.
Bucle for sobre listeners → Transmision.java → Estructurado
Recorre de forma imperativa la lista de listeners para despachar eventos.
## 3. Diagrama de Clases OOP Puro

```
┌─────────────────────────────────────────────────────────────────────┐
│                        <<interface>>                                │
│                     TransmisionListener                             │
│─────────────────────────────────────────────────────────────────────│
│  + onTransmisionIniciada(transmision: Transmision): void            │
│  + onUsuarioUnido(transmision: Transmision, usuario: Usuario): void │
│  + onMensajeEnviado(transmision: Transmision, mensaje: Mensaje): void│
└──────────────────────────┬──────────────────────────────────────────┘
                           │ implements
          ┌────────────────┼────────────────┐
          │                │                │
          ▼                ▼                ▼
┌──────────────┐  ┌──────────────────┐  ┌───────────────────────┐
│ ChatComponent│  │AttendanceComponent│  │ NotificationComponent │
│──────────────│  │──────────────────│  │───────────────────────│
│+onTransmision│  │+onTransmision    │  │+onTransmision         │
│  Iniciada()  │  │  Iniciada()      │  │  Iniciada()           │
│+onUsuario    │  │+onUsuario        │  │+onUsuario             │
│  Unido()     │  │  Unido()         │  │  Unido()              │
│+onMensaje    │  │+onMensaje        │  │+onMensaje             │
│  Enviado()   │  │  Enviado()       │  │  Enviado()            │
└──────────────┘  └──────────────────┘  └───────────────────────┘

┌───────────────────────────────────────────────────────┐
│                      Transmision                      │
│───────────────────────────────────────────────────────│
│ - titulo: String                                      │
│ - profesor: Usuario                                   │
│ - activa: boolean                                     │
│ - asistentes: List<Usuario>                           │
│ - mensajes: List<Mensaje>                             │
│ - listeners: List<TransmisionListener>                │
│───────────────────────────────────────────────────────│
│ + iniciar(): void                                     │
│ + unirUsuario(usuario: Usuario): void                 │
│ + enviarMensaje(usuario: Usuario, texto: String): void│
│ + getEstudiantes(): List<Usuario>         ← NUEVO     │
│ + getNombresAsistentes(): List<String>    ← NUEVO     │
│ + finalizarTransmision(): void                        │
└───────────────────────────────────────────────────────┘
          │ usa                          │ contiene
          ▼                             ▼
┌──────────────────┐          ┌──────────────────────┐
│     Usuario      │          │       Mensaje        │
│──────────────────│          │──────────────────────│
│ - nombre: String │          │ - usuario: Usuario   │
│ - rol: String    │          │ - texto: String      │
│──────────────────│          │──────────────────────│
│ + getNombre()    │◄─────────│ + getUsuario()       │
│ + getRol()       │          │ + getTexto()         │
└──────────────────┘          └──────────────────────┘

┌───────────────────────────────────────────────────────┐
│              TransmisionStats        ← NUEVO          │
│───────────────────────────────────────────────────────│
│ - transmision: Transmision                            │
│───────────────────────────────────────────────────────│
│ + TransmisionStats(transmision: Transmision)          │
│ + mostrarEstadisticas(): void                         │
│ + mostrarAsistentes(): void                           │
│ + contarEstudiantes(): long                           │
└───────────────────────────────────────────────────────┘

┌───────────────────────────────────────────────────────┐
│             AplicacionStreaming       ← NUEVO         │
│───────────────────────────────────────────────────────│
│ - transmision: Transmision                            │
│ - stats: TransmisionStats                             │
│───────────────────────────────────────────────────────│
│ + configurarComponentes(): void                       │
│ + ejecutar(): void                                    │
└───────────────────────────────────────────────────────┘
```
