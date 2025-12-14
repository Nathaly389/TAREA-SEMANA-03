# TAREA-SEMANA-03
using System;

namespace RegistroEstudiante
{
    class Estudiante
    {
        public int Id { get; set; }
        public string Nombres { get; set; }
        public string Apellidos { get; set; }
        public string Direccion { get; set; }

        public string[] Telefonos = new string[3];

        public void MostrarDatos()
        {
            Console.WriteLine("\n--- DATOS DEL ESTUDIANTE ---");
            Console.WriteLine("ID: " + Id);
            Console.WriteLine("Nombres: " + Nombres);
            Console.WriteLine("Apellidos: " + Apellidos);
            Console.WriteLine("Dirección: " + Direccion);

            Console.WriteLine("Teléfonos:");
            for (int i = 0; i < Telefonos.Length; i++)
            {
                Console.WriteLine($"Teléfono {i + 1}: {Telefonos[i]}");
            }
        }
    }

    class Program
    {
        static void Main(string[] args)
        {
            Estudiante estudiante = new Estudiante();

            Console.Write("Ingrese ID: ");
            estudiante.Id = int.Parse(Console.ReadLine());

            Console.Write("Ingrese nombres: ");
            estudiante.Nombres = Console.ReadLine();

            Console.Write("Ingrese apellidos: ");
            estudiante.Apellidos = Console.ReadLine();

            Console.Write("Ingrese dirección: ");
            estudiante.Direccion = Console.ReadLine();

            for (int i = 0; i < estudiante.Telefonos.Length; i++)
            {
                Console.Write($"Ingrese teléfono {i + 1}: ");
                estudiante.Telefonos[i] = Console.ReadLine();
            }

            estudiante.MostrarDatos();
            Console.ReadKey();
        }
    }
}

