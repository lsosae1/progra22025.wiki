# Programación Orientada a Objetos (POO) en Java – 10 Ejemplos Prácticos

Esta guía cubre los conceptos fundamentales de POO usando **Java** con ejemplos **fuera de lo común** (¡no usamos `Persona` ni `Animal`!).

---

## 1. Clase, instancia y atributos

Una clase es un **molde**. Una instancia es un **objeto creado** a partir de la clase. Los atributos son características del objeto.

```java
class Motor {
    String tipo;
    int caballos;
}

class Ejemplo1 {
    public static void main(String[] args) {
        Motor m1 = new Motor();
        m1.tipo = "V8";
        m1.caballos = 400;
        System.out.println("Motor: " + m1.tipo + ", Caballos: " + m1.caballos);
    }
}
```

---

## 2. Métodos: comportamientos

Los métodos representan acciones que puede hacer un objeto.

```java
class Motor {
    String tipo;

    void encender() {
        System.out.println("Motor " + tipo + " encendido.");
    }
}

class Ejemplo2 {
    public static void main(String[] args) {
        Motor m = new Motor();
        m.tipo = "Eléctrico";
        m.encender();
    }
}
```

---

## 3. Constructores para inicialización

Un **constructor** es un método especial que inicializa el objeto con valores al momento de su creación.

```java
class Motor {
    String tipo;
    int caballos;

    Motor(String tipo, int caballos) {
        this.tipo = tipo;
        this.caballos = caballos;
    }
}

class Ejemplo3 {
    public static void main(String[] args) {
        Motor m = new Motor("Diesel", 300);
        System.out.println("Motor: " + m.tipo + ", Caballos: " + m.caballos);
    }
}
```

---

## 4. Encapsulamiento: protección de datos

Usamos `private` para proteger los atributos, y `getters` y `setters` para acceder de forma controlada.

```java
class CuentaBancaria {
    private double saldo;

    public double getSaldo() {
        return saldo;
    }

    public void depositar(double cantidad) {
        if (cantidad > 0)
            saldo += cantidad;
    }
}

class Ejemplo4 {
    public static void main(String[] args) {
        CuentaBancaria cuenta = new CuentaBancaria();
        cuenta.depositar(1000);
        System.out.println("Saldo: " + cuenta.getSaldo());
    }
}
```

---

## 5. Comunicación entre clases

Un objeto puede **contener y usar** otro objeto.

```java
class Pantalla {
    void mostrar(String mensaje) {
        System.out.println("📺 " + mensaje);
    }
}

class Televisor {
    Pantalla pantalla = new Pantalla();

    void encender() {
        pantalla.mostrar("Televisor encendido");
    }
}

class Ejemplo5 {
    public static void main(String[] args) {
        Televisor tv = new Televisor();
        tv.encender();
    }
}
```

---

## 6. Composición: "tiene un"

Una clase puede tener otra clase como **parte de su estructura**.

```java
class CPU {
    String modelo;
    CPU(String modelo) {
        this.modelo = modelo;
    }
}

class Computadora {
    CPU cpu;

    Computadora(String modeloCpu) {
        cpu = new CPU(modeloCpu);
    }

    void mostrarCPU() {
        System.out.println("CPU: " + cpu.modelo);
    }
}

class Ejemplo6 {
    public static void main(String[] args) {
        Computadora pc = new Computadora("Intel i7");
        pc.mostrarCPU();
    }
}
```

---

## 7. Herencia

Una clase hija hereda atributos y métodos de la clase padre.

```java
class Vehiculo {
    void arrancar() {
        System.out.println("Vehículo arrancando...");
    }
}

class Auto extends Vehiculo {
    void tocarBocina() {
        System.out.println("Beep Beep!");
    }
}

class Ejemplo7 {
    public static void main(String[] args) {
        Auto a = new Auto();
        a.arrancar();
        a.tocarBocina();
    }
}
```

---

## 8. Polimorfismo

Un mismo método (`encender`) se comporta diferente según la clase concreta.

```java
class Dispositivo {
    void encender() {
        System.out.println("Encendiendo dispositivo...");
    }
}

class Celular extends Dispositivo {
    void encender() {
        System.out.println("Encendiendo celular...");
    }
}

class Laptop extends Dispositivo {
    void encender() {
        System.out.println("Encendiendo laptop...");
    }
}

class Ejemplo8 {
    public static void main(String[] args) {
        Dispositivo d1 = new Celular();
        Dispositivo d2 = new Laptop();

        d1.encender();
        d2.encender();
    }
}
```

---

## 9. Abstracción (clase abstracta)

Una clase abstracta **define estructura**, pero no puede usarse directamente.

```java
abstract class Sensor {
    abstract void leerDato();
}

class SensorTemperatura extends Sensor {
    void leerDato() {
        System.out.println("Leyendo temperatura...");
    }
}

class Ejemplo9 {
    public static void main(String[] args) {
        Sensor s = new SensorTemperatura();
        s.leerDato();
    }
}
```

---

## 10. Interfaces

Las interfaces definen métodos que deben ser implementados por las clases.

```java
interface Imprimible {
    void imprimir();
}

class Documento implements Imprimible {
    public void imprimir() {
        System.out.println("📄 Imprimiendo documento...");
    }
}

class Ejemplo10 {
    public static void main(String[] args) {
        Imprimible archivo = new Documento();
        archivo.imprimir();
    }
}
```

---

## 🎓 Conclusión

| Concepto         | Descripción                              |
|------------------|-------------------------------------------|
| Clase            | Molde o plantilla                         |
| Objeto           | Instancia de una clase                    |
| Atributo         | Variable dentro de una clase              |
| Método           | Comportamiento de la clase                |
| Encapsulamiento  | Proteger atributos con `private`          |
| Herencia         | Reutilizar atributos y métodos            |
| Polimorfismo     | Diferentes comportamientos para misma acción |
| Abstracción      | Modelo genérico no instanciable           |
| Composición      | Una clase contiene otra                  |
| Interfaz         | Contrato que obliga a implementar métodos |

