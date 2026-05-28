# refactorizado2
using System;
using System.Globalization;

namespace SistemaEnvios
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.Title = "Sistema de Gestión de Envíos";

            MostrarEncabezado();

            decimal montoCompra = LeerDecimalPositivo("Ingrese el monto total de la compra: ");
            int cantidadItems = LeerEnteroPositivo("Ingrese la cantidad de ítems: ");
            TipoCliente tipoCliente = LeerTipoCliente();
            string ciudadDestino = LeerTexto("Ingrese la ciudad de destino (o 'exterior' si es fuera del país): ");

            EnvioService envioService = new EnvioService();

            ResultadoEnvio resultado = envioService.CalcularEnvio(
                montoCompra,
                cantidadItems,
                tipoCliente,
                ciudadDestino
            );

            MostrarResultado(resultado);

            Console.WriteLine("\nPresione cualquier tecla para salir...");
            Console.ReadKey();
        }

        static void MostrarEncabezado()
        {
            Console.WriteLine("=====================================");
            Console.WriteLine("   CALCULADORA DE COSTOS DE ENVÍO");
            Console.WriteLine("=====================================\n");
        }

        static decimal LeerDecimalPositivo(string mensaje)
        {
            decimal valor;

            do
            {
                Console.Write(mensaje);

            } while (!decimal.TryParse(Console.ReadLine(), out valor) || valor <= 0);

            return valor;
        }

        static int LeerEnteroPositivo(string mensaje)
        {
            int valor;

            do
            {
                Console.Write(mensaje);

            } while (!int.TryParse(Console.ReadLine(), out valor) || valor <= 0);

            return valor;
        }

        static string LeerTexto(string mensaje)
        {
            Console.Write(mensaje);
            return Console.ReadLine()?.Trim().ToLower() ?? "";
        }

        static TipoCliente LeerTipoCliente()
        {
            while (true)
            {
                Console.Write("Ingrese el tipo de cliente (nuevo / recurrente): ");

                string input = Console.ReadLine()?.Trim().ToLower();

                if (input == "nuevo")
                    return TipoCliente.Nuevo;

                if (input == "recurrente")
                    return TipoCliente.Recurrente;

                Console.WriteLine("Tipo de cliente inválido.\n");
            }
        }

        static void MostrarResultado(ResultadoEnvio resultado)
        {
            Console.WriteLine("\n========== RESULTADO ==========");
            Console.WriteLine($"Categoría : {resultado.Categoria}");
            Console.WriteLine($"Costo     : {resultado.CostoTotal.ToString("C2", new CultureInfo("es-CO"))}");
        }
    }

    public class EnvioService
    {
        private const decimal COSTO_ENVIO_ESTANDAR = 5000;
        private const decimal COSTO_ENVIO_EXPRESS = 10000;
        private const decimal COSTO_ENVIO_EXTERIOR = 20000;

        public ResultadoEnvio CalcularEnvio(
            decimal monto,
            int items,
            TipoCliente tipoCliente,
            string ciudadDestino)
        {
            ResultadoEnvio resultado = ClasificarEnvio(monto, items, tipoCliente);

            if (EsEnvioExterior(ciudadDestino) &&
                resultado.Categoria != CategoriaEnvio.EnvioGratis)
            {
                resultado.CostoTotal += COSTO_ENVIO_EXTERIOR;
            }

            return resultado;
        }

        private ResultadoEnvio ClasificarEnvio(
            decimal monto,
            int items,
            TipoCliente tipoCliente)
        {
            // Regla 1: Envío gratis
            if (monto >= 150000 &&
                tipoCliente == TipoCliente.Recurrente)
            {
                return new ResultadoEnvio
                {
                    Categoria = CategoriaEnvio.EnvioGratis,
                    CostoTotal = 0
                };
            }

            // Regla 2: Envío express
            if (items >= 5 || monto >= 300000)
            {
                return new ResultadoEnvio
                {
                    Categoria = CategoriaEnvio.EnvioExpress,
                    CostoTotal = COSTO_ENVIO_EXPRESS
                };
            }

            // Regla 3: Envío estándar
            return new ResultadoEnvio
            {
                Categoria = CategoriaEnvio.EnvioEstandar,
                CostoTotal = COSTO_ENVIO_ESTANDAR
            };
        }

        private bool EsEnvioExterior(string ciudadDestino)
        {
            return ciudadDestino.Trim().ToLower() == "exterior";
        }
    }

    public class ResultadoEnvio
    {
        public CategoriaEnvio Categoria { get; set; }
        public decimal CostoTotal { get; set; }
    }

    public enum TipoCliente
    {
        Nuevo,
        Recurrente
    }

    public enum CategoriaEnvio
    {
        EnvioGratis,
        EnvioExpress,
        EnvioEstandar
    }
}
