# PF101
/*
 * Basic Calculator and Temperature Converter
 * =========================================
 * A simple console application that:
 * 1. Performs basic arithmetic operations (+, -, *, /)
 * 2. Converts temperature from Celsius to Fahrenheit
 * 
 * Features:
 * - Double precision for all calculations
 * - Input validation basics
 * - Properly formatted output with rounding
 * - Clear user interface
 * 
 * Author: Grok (xAI assistant)
 * Date: February 2025
 */

using System;

namespace BasicCalculatorAndConverter
{
    class Program
    {
        /// <summary>
        /// Main entry point of the application.
        /// Handles user interaction for both calculator and temperature conversion.
        /// </summary>
        /// <param name="args">Command line arguments (not used)</param>
        static void Main(string[] args)
        {
            // Constant for Celsius to Fahrenheit conversion
            const double FAHRENHEIT_FACTOR = 9.0 / 5.0;
            const double FAHRENHEIT_OFFSET = 32.0;

            // Welcome message
            Console.WriteLine("=====================================");
            Console.WriteLine("  Basic Calculator & Temp Converter  ");
            Console.WriteLine("=====================================\n");

            // ────────────── PART 1: BASIC CALCULATOR ──────────────
            Console.WriteLine("Part 1: Basic Calculator");
            Console.WriteLine("------------------------");

            // Get first number
            Console.Write("Enter first number: ");
            string input1 = Console.ReadLine();
            double number1 = Convert.ToDouble(input1);  // Could also use double.Parse(input1)

            // Get operation choice
            Console.Write("Enter operation (+, -, *, /): ");
            string operation = Console.ReadLine().Trim();

            // Get second number
            Console.Write("Enter second number: ");
            string input2 = Console.ReadLine();
            double number2 = Convert.ToDouble(input2);

            double result = 0;
            bool validOperation = true;

            // Perform calculation based on operation
            switch (operation)
            {
                case "+":
                    result = number1 + number2;
                    break;
                case "-":
                    result = number1 - number2;
                    break;
                case "*":
                    result = number1 * number2;
                    break;
                case "/":
                    if (number2 == 0)
                    {
                        Console.WriteLine("Error: Division by zero!");
                        validOperation = false;
                    }
                    else
                    {
                        result = number1 / number2;
                    }
                    break;
                default:
                    Console.WriteLine("Error: Invalid operation!");
                    validOperation = false;
                    break;
            }

            // Display calculator result (if valid)
            if (validOperation)
            {
                // Using string interpolation and Math.Round
                Console.WriteLine($"{number1} {operation} {number2} = {Math.Round(result, 4)}");
            }

            Console.WriteLine();

            // ────────────── PART 2: TEMPERATURE CONVERTER ──────────────
            Console.WriteLine("Part 2: Celsius to Fahrenheit Converter");
            Console.WriteLine("---------------------------------------");

            // Get Celsius temperature
            Console.Write("Enter temperature in Celsius: ");
            string celsiusInput = Console.ReadLine();
            double celsius = Convert.ToDouble(celsiusInput);

            // Perform conversion using constant factors
            double fahrenheit = (celsius * FAHRENHEIT_FACTOR) + FAHRENHEIT_OFFSET;

            // Display formatted result
            Console.WriteLine($"{Math.Round(celsius, 1)} °C = {Math.Round(fahrenheit, 1)} °F");

            Console.WriteLine("\nThank you for using the calculator & converter!");
            Console.WriteLine("Press any key to exit...");
            Console.ReadKey();
        }
    }
}
