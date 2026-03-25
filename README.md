using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Assignment2
{
    internal class Program
    {
        static void Main(string[] args)
        {

            int num = 4;

            Alphabetic(num);
            Numeric(num);
            Numbers(num);
            Console.ReadLine();
        }


        public static void Alphabetic(int num)
        {
            for (int i = 1; i <=num; i++)
            {
                for (int j = 0; j < i; j++)
                {
                    Console.Write((char)('A' + j));
                }
                for (int j = i-1; j >= 0; j--)
                {
                    Console.Write((char)('A' + j));
                }
                Console.WriteLine();
            }
        }

OUTPUT :

AA
ABBA
ABCCBA
ABCDDCBA





        public static void Numeric(int num)
        {
            for (int i =1; i <= num; i++)
            {
                for (int j =1; j <= i; j ++)
                {
                    Console.Write(j);
                }
                for (int j= i - 1; j>= 1; j--)
                {
                    Console.Write(j);
                }
                Console.WriteLine();
            }
        }


OUTPUT :

1
121
12321
1234321



        public static void Numbers (int num)
        {
            for (int i =1; i <= num; i++)
            {
                for (int j =1; j<= i; j++)
                {

                    Console.Write(i);
                }
                Console.WriteLine();
            }
        }

       
    }
}
OUTPUT :
1
22
333
4444
