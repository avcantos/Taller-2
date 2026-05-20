# Taller-2

Contenido de Jairo Díaz
2. Justificación de Cambios para OOP Puro
2.1 `StatsService` → `TransmisionStats` (clase con estado)
Antes (Procedural/Estático):
```java
public class StatsService {
    public static void mostrarEstadisticas(Transmision transmision) { ... }
    public static void mostrarAsistentes(Transmision transmision) { ... }
}
```
Después (OOP puro):
```java
public class TransmisionStats {
    private final Transmision transmision;

    public TransmisionStats(Transmision transmision) {
        this.transmision = transmision;
    }

    public void mostrarEstadisticas() { ... }
    public void mostrarAsistentes() { ... }
    public long contarEstudiantes() { ... }
}
```
Motivo: En OOP puro, las clases encapsulan tanto datos como comportamiento. Un método estático es esencialmente una función libre; al convertirlo en una instancia con referencia a `Transmision`, el objeto `TransmisionStats` tiene identidad, estado y responsabilidad propios.
---
2.2 `Main.java` → clase `AplicacionStreaming` con método `ejecutar()`
Antes (Procedural):
```java
public class Main {
    public static void main(String[] args) {
        // 50 líneas de instrucciones secuenciales
    }
}
```
Después (OOP puro):
```java
public class AplicacionStreaming {
    private Transmision transmision;
    private TransmisionStats stats;

    public AplicacionStreaming(String titulo, Usuario profesor) {
        this.transmision = new Transmision(titulo, profesor);
        this.stats = new TransmisionStats(transmision);
    }

    public void configurarComponentes() {
        transmision.agregarListener(new ChatComponent());
        transmision.agregarListener(new AttendanceComponent());
        transmision.agregarListener(new NotificationComponent());
    }

    public void ejecutar() {
        transmision.iniciar();
    }
}

public class Main {
    public static void main(String[] args) {
        Usuario profesora = new Usuario("Ana", "profesor");
        AplicacionStreaming app = new AplicacionStreaming("Clase de Paradigmas", profesora);
        app.configurarComponentes();
        app.ejecutar();
    }
}
```
Motivo: El `main` queda reducido al mínimo necesario (punto de entrada). Toda la lógica vive en un objeto con estado y comportamiento propios.
---
2.3 Streams/Lambdas → métodos en `Transmision`
Antes (Funcional en Main):
```java
List<Usuario> estudiantes = transmision.getAsistentes()
    .stream()
    .filter(u -> "estudiante".equals(u.getRol()))
    .collect(Collectors.toList());
```
Después (OOP — método en Transmision):
```java
public List<Usuario> getEstudiantes() {
    List<Usuario> resultado = new ArrayList<>();
    for (Usuario u : asistentes) {
        if ("estudiante".equals(u.getRol())) {
            resultado.add(u);
        }
    }
    return resultado;
}
```
Motivo: En OOP puro, los objetos exponen comportamiento a través de métodos. Filtrar por rol es responsabilidad de `Transmision`, no de quien consume la lista.
---
2.4 Lo que NO puede convertirse completamente en OOP puro
Elemento	Por qué no puede eliminarse 100%
`public static void main(String[] args)`	Es un requisito de la JVM para el punto de entrada. No existe manera de eliminarlo en Java estándar.
La interfaz `TransmisionListener` con el patrón Observer	El patrón Observer es compatible con OOP (es un patrón GoF válido), pero su naturaleza reactiva trasciende el OOP clásico. Se conserva porque es OOP-compatible.
Streams y lambdas	Se reemplazan por bucles `for-each` y métodos auxiliares en esta refactorización.
