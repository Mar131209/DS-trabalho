Java

import Model.Contato;
import Controller.ContatoController;

public class Main {
  public static void main(String[] args) {
    
    System.out.println("--- começando teste do sistema ---");

    // 1. Criar um contato de mentirinha (Preencher o molde)
    Contato c1 = new Contato("Joao Teste", "joao@teste.com", "1199999-8888");

    // 2. Chamar o trabalhador (Controller)
    ContatoController trabalhador = new ContatoController();

    // 3. Mandar salvar
    trabalhador.cadastrar(c1);

    System.out.println("--- final do teste do sistema ---");
  }
}
