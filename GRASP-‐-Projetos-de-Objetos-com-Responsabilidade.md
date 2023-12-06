# GRASP
import java.util.Scanner;

class Projeto {
    String titulo;
    String descricao;
    String requisitos;
    String prazo;

    Projeto(String titulo, String descricao, String requisitos, String prazo) {
        this.titulo = titulo;
        this.descricao = descricao;
        this.requisitos = requisitos;
        this.prazo = prazo;
    }
}

class RepositorioProjeto {
    void salvarProjeto(Projeto projeto) {
        // Lógica para salvar o projeto no repositório
        System.out.println("Projeto salvo com sucesso!");
    }
}

class ControladorProjeto {
    RepositorioProjeto repositorio;

    ControladorProjeto(RepositorioProjeto repositorio) {
        this.repositorio = repositorio;
    }

    boolean validarDados(Projeto projeto) {
        return projeto.titulo != null && projeto.descricao != null && projeto.requisitos != null && projeto.prazo != null;
    }

    void criarProjeto(Projeto projeto) {
        if (validarDados(projeto)) {
            repositorio.salvarProjeto(projeto);
        } else {
            System.out.println("Dados do projeto inválidos. Por favor, verifique e tente novamente.");
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Digite o título do projeto: ");
        String titulo = scanner.nextLine();

        System.out.print("Digite a descrição do projeto: ");
        String descricao = scanner.nextLine();

        System.out.print("Digite os requisitos do projeto: ");
        String requisitos = scanner.nextLine();

        System.out.print("Digite o prazo do projeto: ");
        String prazo = scanner.nextLine();

        Projeto novoProjeto = new Projeto(titulo, descricao, requisitos, prazo);

        RepositorioProjeto repositorio = new RepositorioProjeto();
        ControladorProjeto controlador = new ControladorProjeto(repositorio);
        controlador.criarProjeto(novoProjeto);

        scanner.close();
    }
}
![Captura de tela 2023-12-06 192155](https://github.com/LeviGabriel867/Analise-e-projeto-de-sistemas/assets/137243224/003c4680-f607-45ee-b912-7fd6f2ce1488)
![Captura de tela 2023-12-06 192250](https://github.com/LeviGabriel867/Analise-e-projeto-de-sistemas/assets/137243224/61491e62-f40e-4af8-b907-1ed684c9b790)
![Captura de tela 2023-12-06 192304](https://github.com/LeviGabriel867/Analise-e-projeto-de-sistemas/assets/137243224/8dbc3101-03b1-4429-a6c6-279d472b6440)
