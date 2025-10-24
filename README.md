# Avalia-ao-1--Sistema-escolar
Codigo em Java sobre sistema escolar de notas.
import java.util.Scanner;

public class CalculadoraMediasEscolares {

    public static void main(String[] args) {
        // Objeto Scanner para receber entrada do usuário
        Scanner scanner = new Scanner(System.in);

        // Array para armazenar as 8 notas anuais (2 por bimestre)
        // Posições: [0, 1] = Bimestre 1, [2, 3] = Bimestre 2, 
        //           [4, 5] = Bimestre 3, [6, 7] = Bimestre 4
        double[] notas = new double[8];

        System.out.println("--- Sistema de Cálculo de Médias Escolares ---");
        System.out.println("Informe as 8 notas anuais (ex: 7.5):");

        // 1. Receber as 8 notas
        for (int i = 0; i < 8; i++) {
            // Determinar o bimestre e o número da nota para a mensagem
            int bimestre = (i / 2) + 1;
            int numNota = (i % 2) + 1;
            
            System.out.printf("Nota %d do %dº Bimestre: ", numNota, bimestre);
            
            // Tratamento básico para garantir que o input seja um número
            while (!scanner.hasNextDouble()) {
                System.out.println("Entrada inválida. Digite um número decimal para a nota:");
                scanner.next(); // Limpa o buffer de entrada inválida
                System.out.printf("Nota %d do %dº Bimestre: ", numNota, bimestre);
            }
            notas[i] = scanner.nextDouble();
        }

        // 2. Calcular as Médias Bimestrais
        System.out.println("\n--- Médias Bimestrais ---");
        double mediaBim1 = (notas[0] + notas[1]) / 2.0;
        double mediaBim2 = (notas[2] + notas[3]) / 2.0;
        double mediaBim3 = (notas[4] + notas[5]) / 2.0;
        double mediaBim4 = (notas[6] + notas[7]) / 2.0;

        System.out.printf("Média do 1º Bimestre: %.2f%n", mediaBim1);
        System.out.printf("Média do 2º Bimestre: %.2f%n", mediaBim2);
        System.out.printf("Média do 3º Bimestre: %.2f%n", mediaBim3);
        System.out.printf("Média do 4º Bimestre: %.2f%n", mediaBim4);

        // 3. Calcular as Médias Semestrais (Média dos Bimestres)
        System.out.println("\n--- Médias Semestrais ---");
        
        // 1º Semestre = Média do 1º e 2º Bimestres
        double mediaSem1 = (mediaBim1 + mediaBim2) / 2.0;
        
        // 2º Semestre = Média do 3º e 4º Bimestres
        double mediaSem2 = (mediaBim3 + mediaBim4) / 2.0;

        System.out.printf("Média do 1º Semestre: %.2f%n", mediaSem1);
        System.out.printf("Média do 2º Semestre: %.2f%n", mediaSem2);

        // 4. Calcular a Média Final Anual
        // Média Final = Média das 8 notas ou Média dos 4 bimestres ou Média dos 2 semestres
        // O resultado deve ser o mesmo, vamos calcular pela média dos 4 bimestres.
        double mediaFinal = (mediaBim1 + mediaBim2 + mediaBim3 + mediaBim4) / 4.0;
        
        System.out.println("\n--- Média Final Anual ---");
        System.out.printf("Média Final: %.2f%n", mediaFinal);
        
        // Exemplo de condicional para aprovação (assumindo média mínima 7.0)
        double mediaMinima = 7.0;
        if (mediaFinal >= mediaMinima) {
            System.out.println("Resultado: APROVADO!");
        } else {
            System.out.println("Resultado: REPROVADO (ou em Exame Final/Recuperação).");
        }

        // Fecha o Scanner
        scanner.close();
    }
}
