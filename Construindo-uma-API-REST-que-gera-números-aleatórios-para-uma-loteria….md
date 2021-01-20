Neste artigo, construiremos uma aplicação API REST que gera apostas para uma loteria utilizando java como linguagem com Spring Boot, JPA e Hibernate.

Antes de colocar a mão na massa, gostaria de salientar o porquê da escolha de tais tecnologias:

## Java - é uma linguagem de programação extremamente robusta, com várias bibliotecas disponíveis, na qual utilizarei como back-end;

## Spring Boot - é um framework para a plataforma java. A grande vantagem de utilizar este framework é que este encapsula muitas tarefas corriqueiras, otimizando o tempo e aumentando a produtividade;

## JPA e Hibernate  - JPA  é uma API padrão da linguagem java que faz uma interface comum para framework de persistência de dados. E o framework que utilizarei será o Hibernate que faz o mapeamento objeto-relacional. A grande vantagem de utilizar essas duas tecnologias é que não precisaremos nos preocupar em escrever toda aquela sintaxe de banco de dados, criação de tabela e métodos de inserção, deleção e atualização, já que essas tecnologias transformam automaticamente entidades/classes em tabelas, e já vem encapsulados vários métodos comuns para desenvolvedores.

Maven - O Maven é uma ferramenta de integração de projetos. É responsável por gerenciar dependências, controlar versão de artefatos, gerar relatórios de produtividade, garantir execução de testes e manter o nível de qualidade do código. A grande vantagem é a centralização das responsabilidades nessa ferramenta, ao invés de você ficar quebrando a cabeça para instalar bibliotecas de tecnologias diferentes.

Agora vamos colocar a mão na massa…

Utilizaremos a IDE Eclipse para o desenvolvimento deste app.


Nós utilizaremos três camadas para organizar nosso código:

	Controller - responsável por controlar o fluxo, enviar e receber as requisições;

Model - onde conterá nossas entidades/classes/tabelas, que serão importantíssimas para a criação e validação da nossa regra de negócios;

Repository - responsável pela persistência dos dados. A nossa regra de negócios funcionará da seguinte maneira: construiremos um endpoint que receberá o e-mail da pessoa e retornará um objeto de resposta com os números sorteados para a aposta, e um segundo para listar todas as apostas de um solicitante, passando seu e-mail como parâmetro.

O nosso modelo relacional funcionará da seguinte forma:


A imagem acima é bem intuitiva. O relacionamento das classes será de 1:N, ou seja, um usuário/e-mail poderá ter várias apostas, então, para isso, construiremos duas classes no pacote model: Usuario e Aposta.





Camada Model

Esta camada será responsável por conter as classes Usuario e Aposta.

A classe Usuário conterá dois atributos: idUsuario e email. A primeira será do tipo Long com a anotação @Id (chave primária) e @generatedValue…(o banco de dados se encarregará de gerar ids sequenciais), e a segunda será do tipo String com a anotação @Column…(atributo unique e não nulo). A classe terá anotação @Entity, ou seja, para que ela seja persistida como tabela no banco de dados, e a anotação @Data garante que os métodos getters e setters sejam gerados e encapsulados.

Veja o código abaixo:

@Data
@Entity
public class Usuario {
	
	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	private Long idUsuario;
	
	@Column(unique = true, nullable = false)
	private String email;
}



A Classe Aposta seguirá o mesmo ritmo. Terá 3 atributos: idAposta que será a chave  primária e terá seus ids gerados automaticamente, Usuario, do tipo usuário, que terá anotações @ManyToOne..., @JoinColumn... para que a chave primária da classe Usuario seja a chave estrangeira da classe Aposta. Colocamos também a anotação @Table(unique… para que os atributos idUsuario e numeroGerado sejam um atributo unique composto, para que um mesmo e-mail não tenha duas apostas iguais.

Veja o código abaixo:

@Table(uniqueConstraints = @UniqueConstraint(columnNames = {"idUsuario", "numeroGerado"})) 
@Data
@Entity
@NoArgsConstructor
public class Aposta {
	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	private Long idAposta;
	
	@ManyToOne
	@JoinColumn(name = "idUsuario")
	@JsonIgnore
	private Usuario usuario;
	
	
@Column(nullable = false)
	private String numeroGerado;

	public Aposta(String numeroGerado) {
		super();
		this.numeroGerado = numeroGerado;
	}



Camada Repository

Essa camada possui duas interfaces: UsuarioRepository e ApostaRepository

A classe UsuarioRepository será responsável por persistir os dados da classe Usuário na tabela usuario do banco de dados. Ela estende a classe JpaRepository, cujos parâmetros serão o tipo Usuário do pacote model e o tipo do atributo que contém a chave primária da mesma classe. Criamos um método que recebe uma String (email) e devolve uma lista do tipo Usuario. Veja o código abaixo:

@Repository
public interface UsuarioRepository extends JpaRepository<Usuario, Long> {
	
	@Transactional(readOnly=true)
	Optional<Usuario> findByEmail(String email);
	
}

A classe ApostaRepository também será da mesma forma. Criaremos um método que recebe um objeto do tipo Usuário e devolve uma lista do tipo Aposta. Veja o código abaixo:



@Repository
public interface ApostaRepository extends JpaRepository<Aposta, Long> {
	
	
@Transactional(readOnly=true)
	List<Aposta> findByUsuario(Usuario usuario);

}


Camada Controller

Esta classe é onde terá nossos endpoints, que  consumirão nossa API REST e controlará o fluxo das requisições. Conterá uma classe: ApostaController.

Primeiro de tudo, vamos declarar dois atributos do tipo ApostaRepository e UsuarioRepository, pois eles serão responsáveis por implementar os métodos destas classes para comunicação com o banco de dados. A anotação @Autowired implementa injeção de dependências do Spring. Veja o código abaixo:

@Autowired
	private ApostaRepository apostaRepository;
	
	@Autowired
	private UsuarioRepository usuarioRepository;


Ela terá dois métodos, um método para listar as apostas de um solicitante, passando como parâmetro uma String (e-mail), e a outra para cadastrar uma nova aposta, passando como parâmetro um objeto do tipo Usuário (e-mail).

O método novaAposta receberá um objeto do tipo Usuário e verificará se o usuário já existe na tabela usuario do banco de dados. Se não existir, a tabela usuário será alimentada com as informações do solicitante, que no caso é só o e-mail, e gerará uma nova aposta na tabela aposta do banco de dados. Caso contrário, se o usuário já existir, apenas a tabela aposta será alimentada junto com a chave primária da tabela usuario que é estrangeira na tabela aposta. A anotação @PostMaping indica que o solicitante enviará uma requisição para escrita de dados.Obs: (O método gerarNumeroNovaAposta() será explicado em mais detalhes logo adiante). Veja o código abaixo:

@PostMapping
	@ResponseStatus(HttpStatus.CREATED)
	public Aposta novaAposta(@RequestBody Usuario usuarioRequest) throws Exception {
		Usuario usuario = null;
		Optional<Usuario> usuarioOptional =  usuarioRepository.findByEmail(usuarioRequest.getEmail());
	
		
		if (usuarioOptional.isPresent()) {
			usuario = usuarioOptional.get();
		} else {
			usuario = new Usuario();
			usuario.setEmail(usuarioRequest.getEmail());
			usuarioRepository.save(usuario);
		}
		
		List<Aposta> apostasJaRealizadasUsuario = apostaRepository.findByUsuario(usuario);
		
		Aposta aposta = new Aposta();
		aposta.setUsuario(usuario);
		aposta.setNumeroGerado(ApostaUtil.gerarNumeroNovaAposta(apostasJaRealizadasUsuario));
		
		return apostaRepository.save(aposta);
	}


O método listarApostas receberá como parâmetro uma String (email) e retornará a lista de apostas do solicitante. Se o usuário não existir, será retornada uma mensagem com o conteúdo “Usuario não cadastrado”. A anotação @GetMapping(“{emailUsuario}) indica que enviaremos uma requisição de busca na tabela, passando como parâmetro a variável emailUsuario. Veja o código abaixo:

@GetMapping("{emailUsuario}")
	public List<Aposta> listarApostas(@PathVariable String emailUsuario) throws Exception {
		Optional<Usuario> usuarioOptional  = usuarioRepository.findByEmail(emailUsuario);
		
		
		return usuarioOptional.map(u -> { 
			return apostaRepository.findByUsuario(u);
		}).orElseThrow(() -> new Exception("Usuário não cadastrado"));
		
	}


E por último, vamos falar da nossa classe ApostaUtil, que conterá nossa regra de negócios. Nesta classe será implementado nosso código que gerará um número aleatório para apostas, no qual será utilizado o método novaAposta da classe ApostaController. Com isso, será gerado um array de seis posições, sendo que cada posição é resultado do sorteio de números de 0 a 60, utilizando a classe Random.
Depois, os arrays serão ordenados para que, posteriormente, no banco de dados, seja mais fácil fazer a validação se existem números de apostas repetidos para o mesmo usuário.

Vale salientar, também, que aplicamos um método de recursividade para que se uma aposta gerada já existir para o usuário, que seja gerada uma nova aposta. O array será retornado para o tipo String. Veja o código abaixo:

public final class ApostaUtil {
	
	public static String gerarNumeroNovaAposta(List<Aposta> apostasJaRealizadas) {
		
		String numeroGerado;
		int[] array = new int[6];
		Random gerador = new Random();
		for(int i = 0 ; i < 6; i++) {
            array[i] = gerador.nextInt(60);
         }
		Arrays.sort(array);
		numeroGerado = Arrays.toString(array);
		
		Aposta novaAposta = new Aposta(numeroGerado);
		
		if (apostasJaRealizadas.contains(novaAposta)) {
			gerarNumeroNovaAposta(apostasJaRealizadas);
		} 
		
		return numeroGerado;
	}

}


Implementando a aplicação para produção na WEB

Poderíamos utilizar diversas plataformas de produção, mas, como exemplo, utilizaremos a plataforma do Heroku, no site https://www.heroku.com/.

Primeiramente, no arquivo application.properties do Spring Boot da sua IDE, nós precisamos colocar a url do Banco de Dados fornecida a você pelo Heroku:

spring.datasource.url=nossaurl

Depois disso, em vez de adicionar a app pelo site, podemos interagir pela linha de comando baixando aplicativo Heroku CLI pelo site https://devcenter.heroku.com/.

Agora precisamos que a aplicação seja iniciada no git. No terminal de comando da sua IDE, digitando os comandos:

git init

git add .

Git commit -am “Comit”

Agora vamos fazer o login no Heroku, digitando o comando login e passando o e-mail e senha:

Email: teste@teste.com.br
Password: ********



Agora vamos criar nossa aplicação no Heroku, digitando o comando:

heroku create loteria

Agora vamos vincular um banco de dados (Postgree)  a nossa aplicação, digitando o comando:

heroku addons:create heroku-postgresql:hobby-dev

Vamos usar o comando git novamente para enviar o código fonte para o servidor:

git push heroku master

Agora, para abrir a nossa aplicação, vamos digitar o comando:

heroku open

Concluído, agora a nossa aplicação está em produção…


Vamos testar a nossa aplicação?

Vamos utilizar o software Postman para enviar e receber nossas requisições via HTTP para a nossa API REST.

@RestController
@RequestMapping("/apostas")
public class ApostaController {
           //code
          //code
          ……..

No código acima, a classe ApostaController tem duas anotações: @RestController e @RequestMaping. A primeira indica que essa classe será responsável por consumir nossa API REST, e a segunda será responsável por receber requisições e tratá-las via HTTP no endereço “ipdoservidor/apostas”.



Vamos fazer uma requisição via POST para gravar dados de apostas do solicitante:

{
    "email" : "lpoesouza@gmail.com"
}
 
No código acima, enviei uma requisição no fomato JSON.
 


 
{
    "idAposta": 1,
    "numeroGerado": "[8, 11, 16, 19, 29, 46]"
}


Agora recebemos de volta a resposta da requisição em formato JSON com o idAposta e o numeroGerado gravado no banco de dados

{
    "email" : "lpoesouza@gmail.com"
}
 
No código acima, enviei uma outra requisição no fomato JSON com o mesmo parâmetro (e-mail):.
 


 
{
        "idAposta": 2,
        "numeroGerado": "[2, 13, 18, 28, 34, 55]"
    }
 


Recebemos novamente de volta a resposta da requisição em formato JSON com o idAposta e o numeroGerado gravado no banco de dados

Agora, vamos fazer uma requisição via GET para buscar dados de um solicitante passando como parâmetro no endereço o e-mail:

[
    {
        "idAposta": 1,
        "numeroGerado": "[8, 11, 16, 19, 29, 46]"
    },
    {
        "idAposta": 2,
        "numeroGerado": "[2, 13, 18, 28, 34, 55]"
    }
]

No caso acima, nós adicionamos outra aposta para o mesmo solicitante e fizemos  a busca, informando o endereço da requisição + o parâmetro (e-mail) do solicitante (“ipdoservidor:8080/apostas/lpoesouza@gmail.com”) e, como resultado, recebemos a lista de apostas em formato JSON do solicitante.

Nos dois casos, a Classe ApostaController acionou os métodos novaAposta e listarApostas para inserção e busca no banco de dados.


Finalizando…

Conseguimos desenvolver uma aplicação API REST que gera apostas para um solicitante, utilizando Java, Spring Boot, JPA, Hibernate, Maven e outras tecnologias já embutidas.

Desenvolvido por Luiz Pedro de Oliveira e Souza
E-mail: lpoesouza@gmail.com
Contato: (61) 98352 - 1484 / (61) 3386 - 1323

