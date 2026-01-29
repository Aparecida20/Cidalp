import java.time.LocalDate;
import java.util.ArrayList;
import java.util.Scanner;

public class Main {
    static Persistencia persistencia; 
    static Repositorio repo = Repositorio.getInstance();
    static Usuario usuarioLogado = null;

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("Deseja usar JSON (1) ou BinÃ¡rio (2)?");
        int escolha = sc.nextInt();
        sc.nextLine();
        
        persistencia = (escolha == 1) ? new JsonAdapter() : new ArquivoUtil();

        repo.getUsuarios().addAll(persistencia.carregarUsuarios());
        repo.getTrilhas().addAll(persistencia.carregarTrilhas());

        if (repo.getUsuarios().isEmpty()) {
            repo.getUsuarios().add(new Usuario(
                    "admin", "123", "Rua A", LocalDate.of(1990, 1, 1)
            ));
            persistencia.salvarUsuarios(repo.getUsuarios());
        }

        int opcao;
        do {
            System.out.println("\n=== MENU ===");
            System.out.println("1 - Login");
            System.out.println("2 - Criar trilha");
            System.out.println("3 - Listar trilhas");
            System.out.println("4 - Adicionar trilha aos favoritos");
            System.out.println("0 - Sair");
            System.out.print("OpÃ§Ã£o: ");
            opcao = sc.nextInt();
            sc.nextLine();

            switch (opcao) {
                case 1 -> login(sc);
                case 2 -> criarTrilha(sc);
                case 3 -> listarTrilhas();
                case 4 -> adicionarFavorito(sc);
            }
        } while (opcao != 0);

        persistencia.salvarUsuarios(repo.getUsuarios());
        persistencia.salvarTrilhas(repo.getTrilhas());
        sc.close();
    }

    static void login(Scanner sc) {
        System.out.print("Nome: ");
        String nome = sc.nextLine();
        System.out.print("Senha: ");
        String senha = sc.nextLine();

        for (Usuario u : repo.getUsuarios()) {
            if (u.nome.equals(nome) && u.senha.equals(senha)) {
                usuarioLogado = u;
                System.out.println("Login realizado!");
                return;
            }
        }
        System.out.println("UsuÃ¡rio ou senha invÃ¡lidos.");
    }

    static void criarTrilha(Scanner sc) {
        if (usuarioLogado == null) {
            System.out.println("FaÃ§a login primeiro.");
            return;
        }

        System.out.print("Nome da trilha: ");
        Trilha trilha = new Trilha(sc.nextLine());

        System.out.print("Quantidade de pontos: ");
        int qtd = sc.nextInt();

        for (int i = 0; i < qtd; i++) {
            System.out.print("Log: ");
            int log = sc.nextInt();
            System.out.print("Lat: ");
            int lat = sc.nextInt();
            trilha.adicionarPonto(new Ponto(log, lat));
        }

        repo.getTrilhas().add(trilha);
        persistencia.salvarTrilhas(repo.getTrilhas());
        System.out.println("Trilha salva com sucesso!");
    }

    static void listarTrilhas() {
        ArrayList<Trilha> trilhas = repo.getTrilhas();
        for (int i = 0; i < trilhas.size(); i++) {
            System.out.println(i + " - " + trilhas.get(i));
        }
    }

    static void adicionarFavorito(Scanner sc) {
        if (usuarioLogado == null) {
            System.out.println("FaÃ§a login primeiro.");
            return;
        }

        listarTrilhas();
        System.out.print("Escolha a trilha: ");
        int idx = sc.nextInt();

        if (idx >= 0 && idx < repo.getTrilhas().size()) {
            usuarioLogado.adicionarFavorita(repo.getTrilhas().get(idx));
            persistencia.salvarUsuarios(repo.getUsuarios());
        }
    }
}
