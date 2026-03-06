# Progama-ao_Orientada_a_Objetos_Po

codigo em java

import java.util.Scanner;


public class Aula {
    public static void main(String[] args) {
            Scanner scanner = new Scanner(System.in);
            //Criamos um objeto chamado scanner.
            //System.in significa entrada de dados pelo teclado.
            //Ou seja, agora o programa pode ler números digitados pelo usuário.

            int numero;
            int maior = Integer.MIN_VALUE;
            //Integer.MIN_VALUE começa com o menor valor possível para garantir que qualquer número digitado será maior.

            int menor = Integer.MAX_VALUE;
            //Integer.MAX_VALUE começa com o maior valor possível para garantir que qualquer número digitado será menor.

            for (int i = 1; i <= 5; i++)
                //O for repete 5 vezes para ler os 5 números.
                //Esse for faz o programa repetir 5 vezes.
                //int i = 1 → começa no 1
                //i <= 5 → repete até 5
                //i++ → aumenta 1 a cada repetição
                //Assim o usuário digita 5 números.
                
                 {
                System.out.print("Digite o " + i + "º número: ");
                numero = scanner.nextInt();
                //Mostra a mensagem pedindo o número.
                     // scanner.nextInt() lê um número inteiro digitado pelo usuário.
                     //Esse número é guardado na variável numero.

                if (numero > maior) {
                    maior = numero;
                }

                if (numero < menor) {
                    menor = numero;
                }
            }

            System.out.println("Maior número: " + maior);
            System.out.println("Menor número: " + menor);

            scanner.close();
        }
    }
