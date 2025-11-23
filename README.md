import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner scanner = new Scanner(System.in);

        System.out.print("Ingrese el límite máximo de productos a registrar: ");
        int limite = scanner.nextInt();

        while (limite <= 0) {
            System.out.print("El límite debe ser mayor a 0. Ingrese nuevamente: ");
            limite = scanner.nextInt();
        }

        int contador = 0;

        double totalIVA = 0;
        double totalIMC = 0;
        double totalVentas = 0;

        while (contador < limite) {

            System.out.println("\nRegistro del producto " + (contador + 1));

            System.out.print("Nombre del producto: ");
            scanner.nextLine();
            String nombre = scanner.nextLine();


            System.out.print("Precio base: ");
            double precioBase = scanner.nextDouble();

            while (precioBase <= 0) {
                System.out.print("El precio debe ser positivo. Ingrese nuevamente: ");
                precioBase = scanner.nextDouble();
            }

            System.out.print("Tiene IVA 1 = sí, 0 = no: ");
            int tieneIVA = scanner.nextInt();

            while (tieneIVA != 0 && tieneIVA != 1) {
                System.out.print("Entrada inválida. Ingrese 1 para sí o 0 para no: ");
                tieneIVA = scanner.nextInt();
            }


            double iva = (tieneIVA == 1) ? precioBase * 0.12 : 0;
            double imc = precioBase * 0.015;
            double precioFinal = precioBase + iva + imc;


            totalIVA += iva;
            totalIMC += imc;
            totalVentas += precioFinal;

            System.out.println("\n--- Detalle del producto registrado ---");
            System.out.println("Nombre: " + nombre);
            System.out.println("Precio base: " + precioBase);
            System.out.println("IVA: $" + iva);
            System.out.println("IMC (1.5%): " + imc);
            System.out.println("Precio final: " + precioFinal);

            contador++;
        }


        System.out.println("Resuemn del dia ");

        System.out.println("Cantidad total de productos: " + contador);
        System.out.println("Total recaudado en IVA: " + totalIVA);
        System.out.println("Total recaudado en IMC: " + totalIMC);
        System.out.println("Monto total de ventas: " + totalVentas);

    }
}
