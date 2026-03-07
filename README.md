# Progama-ao_Orientada_a_Objetos_Po

## codigo em java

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


### codigo do professor 

import java.util.Scanner;

public class Exercicio {
    public static void main(String[] args) {
        Scanner teclado = new Scanner(System.in);

        int num;
        int max = 0;
        int min = 999999;
        int soma = 0;
        System.out.println("digite na sequencia 5 numeros(inteiros, maior que zero");
        for (int i = 0; i < 3; i++) {
            System.out.println("leitura: ");
            num = teclado.nextInt();
            if (num > max) {
                max = num;
            }

            if (num < min) {
                min = num;
            }

            soma = soma + num;
        }
            float media = soma/3;
            System.out.println("Maior numero: " + max);
            System.out.println("Menor numero: " + min);
            System.out.println("Media: " + media);

    }

}


## codigo professor pessoa

class Pessoa{
    String nome;
    int idade;
    public void adicionandoInfo(String n, int id){
        this.nome = n;
        this.idade = id;
    }
    public void mostreInfo(){
        System.out.println("nome: ," +this.nome+ ",idade:" +this.idade);


    }

}


public class Exe2 {
    public static void main(String[] args) {
        Pessoa p1 = new Pessoa();
        p1.adicionandoInfo("João",22);

        Pessoa p2 = new Pessoa();
        p2.adicionandoInfo("Jose", 33);

        p1.mostreInfo();
        p2.mostreInfo();
    }
}

