[Automovil.java](https://github.com/user-attachments/files/36742140/Automovil.java)
package com.ejemplo.vehiculos;

/** Clase hija que hereda los atributos y métodos de Vehiculo. */
public class Automovil extends Vehiculo {
    private int numeroPuertas;

    public Automovil(String marca, String modelo, int anio, int numeroPuertas) {
        super(marca, modelo, anio); // Llama al constructor de la clase padre.
        this.numeroPuertas = numeroPuertas;
    }

    // Sobrescritura: mismo método, comportamiento especializado.
    @Override
    public String describir() {
        return "Automóvil: " + marca + " " + modelo + ", " + numeroPuertas
                + " puertas, año " + getAnio() + ".";
    }

    public int getNumeroPuertas() { return numeroPuertas; }
    public void setNumeroPuertas(int numeroPuertas) {
        if (numeroPuertas < 2 || numeroPuertas > 5) {
            throw new IllegalArgumentException("Número de puertas no válido.");
        }
        this.numeroPuertas = numeroPuertas;
    }
}
