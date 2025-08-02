# Onde começar

[Entendendo um Database Ledger e qual o seu propósito](https://www.architecture-weekly.com/p/building-your-own-ledger-database)

# Resolvendo o nosso problema

É fundamental recalcular todo o estado do livro, sempre que aplicarmos uma publicadora, autor ou quaisquer um dos campos que afete o livro e que ele precise voltar para um estado anterior no futuro (data de publicação ou categoria, por exemplo). Ou para caso o autor ou publicadora sejam inativados

Caso a gente não realize os steps para recalcular, estamos sujeitos à race conditions e a aplicar contratos, publicadoras ou campos de algo que já foi inativado, resultando em um dado inconsistente.

**É fundamental adicionar o @Version em TODAS as entidades envolvidas** 

Entenda o fluxo abaixo

![Diagrama de Sequencia](/images/diagrama-de-sequencia.png)


## Entidades

### Schema

![Schemas](/images/schema-base-de-dados.png)

```sql
CREATE TABLE livro (
    id BIGINT PRIMARY KEY,
    nome VARCHAR(255) NOT NULL,
    ano_publicacao INT NOT NULL,
    categoria VARCHAR(50) NOT NULL,
    valor DECIMAL(10,2) NOT NULL,
    autor_id BIGINT,
    publicadora_id BIGINT,
    version BIGINT NOT NULL DEFAULT 0  -- Adicionado
);

CREATE TABLE autor (
    id BIGINT PRIMARY KEY,
    nome VARCHAR(255) NOT NULL,
    ativo BOOLEAN NOT NULL DEFAULT true,
    version BIGINT NOT NULL DEFAULT 0  -- Adicionado
);

CREATE TABLE publicadora (
    id BIGINT PRIMARY KEY,
    nome VARCHAR(255) NOT NULL,
    ativo BOOLEAN NOT NULL DEFAULT true,
    version BIGINT NOT NULL DEFAULT 0  -- Adicionado
);

CREATE TABLE operacao_livro (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    tipo VARCHAR(50) NOT NULL,
    livro_id BIGINT NOT NULL,
    autor_id BIGINT,
    publicadora_id BIGINT,
    ano_publicacao INT,
    categoria VARCHAR(50),
    data_operacao TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    version BIGINT NOT NULL DEFAULT 0,  -- Adicionado
    FOREIGN KEY (livro_id) REFERENCES livro(id),
    FOREIGN KEY (autor_id) REFERENCES autor(id),
    FOREIGN KEY (publicadora_id) REFERENCES publicadora(id)
);

CREATE TABLE operacao_sistema (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    tipo VARCHAR(50) NOT NULL,
    autor_id BIGINT,
    publicadora_id BIGINT,
    data_operacao TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    version BIGINT NOT NULL DEFAULT 0,  -- Adicionado
    FOREIGN KEY (autor_id) REFERENCES autor(id),
    FOREIGN KEY (publicadora_id) REFERENCES publicadora(id)
);
```

### Entidades Java

```java
// Livro.java
@Entity
public class Livro {
    @Id
    private Long id;
    private String nome;
    private Integer anoPublicacao;
    private String categoria;
    private BigDecimal valor;
    
    @ManyToOne
    private Autor autor;
    
    @ManyToOne
    private Publicadora publicadora;
    
    @Version
    private Long version;
    
    // Getters e Setters
}

// Autor.java
@Entity
public class Autor {
    @Id
    private Long id;
    private String nome;
    private boolean ativo;
    
    @Version
    private Long version;
    
    // Getters e Setters
}

// Publicadora.java
@Entity
public class Publicadora {
    @Id
    private Long id;
    private String nome;
    private boolean ativo;
    
    @Version
    private Long version;
    
    // Getters e Setters
}

// OperacaoLivro.java
@Entity
public class OperacaoLivro {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String tipo;
    
    @ManyToOne
    private Livro livro;
    
    @ManyToOne
    private Autor autor;
    
    @ManyToOne
    private Publicadora publicadora;
    
    private Integer anoPublicacao;
    private String categoria;
    private Instant dataOperacao;
    
    @Version
    private Long version;
    
    // Getters e Setters
}

// OperacaoSistema.java
@Entity
public class OperacaoSistema {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String tipo;
    
    @ManyToOne
    private Autor autor;
    
    @ManyToOne
    private Publicadora publicadora;
    
    private Instant dataOperacao;
    
    @Version
    private Long version;
    
    // Getters e Setters
}
```

### Repositories

```java
public interface LivroRepository extends JpaRepository<Livro, Long> {}
public interface AutorRepository extends JpaRepository<Autor, Long> {}
public interface PublicadoraRepository extends JpaRepository<Publicadora, Long> {}

public interface OperacaoLivroRepository extends JpaRepository<OperacaoLivro, Long> {
    List<OperacaoLivro> findByLivroIdOrderByDataOperacaoAsc(Long livroId);
    List<Long> findDistinctLivroIdsByAutorId(Long autorId);
}

public interface OperacaoSistemaRepository extends JpaRepository<OperacaoSistema, Long> {
    boolean existsByTipoAndAutorIdAndDataOperacaoLessThanEqual(
        String tipo, Long autorId, Instant data);
    
    boolean existsByTipoAndPublicadoraIdAndDataOperacaoLessThanEqual(
        String tipo, Long publicadoraId, Instant data);
}
```

### Services e regras para montar o Ledger

```java
@Service
public class LivroService {
    private final LivroRepository livroRepo;
    private final AutorRepository autorRepo;
    private final PublicadoraRepository publicadoraRepo;
    private final OperacaoLivroRepository opLivroRepo;
    private final OperacaoSistemaRepository opSistemaRepo;

    public LivroService(LivroRepository livroRepo, AutorRepository autorRepo,
                       PublicadoraRepository publicadoraRepo, OperacaoLivroRepository opLivroRepo,
                       OperacaoSistemaRepository opSistemaRepo) {
        this.livroRepo = livroRepo;
        this.autorRepo = autorRepo;
        this.publicadoraRepo = publicadoraRepo;
        this.opLivroRepo = opLivroRepo;
        this.opSistemaRepo = opSistemaRepo;
    }

    // ===== OPERAÇÕES PRINCIPAIS =====
    @Transactional
    public void registrarLivro(Livro livro) {
        livro = livroRepo.save(livro);
        criarOperacaoLivro("REGISTRO", livro, null, null, 
                           livro.getAnoPublicacao(), livro.getCategoria());
    }

    @Transactional
    public void aplicarAutor(Long livroId, Long autorId, String categoria, Integer ano) {
        Livro livro = livroRepo.findById(livroId).orElseThrow();
        Autor autor = autorRepo.findById(autorId).orElseThrow();
        criarOperacaoLivro("APLICAR_AUTOR", livro, autor, null, ano, categoria);
        recalcEstadoLivro(livroId);
    }

    @Transactional
    public void inativarAutor(Long autorId) {
        Autor autor = autorRepo.findById(autorId).orElseThrow();
        autor.setAtivo(false);
        autorRepo.save(autor);

        OperacaoSistema opSistema = new OperacaoSistema();
        opSistema.setTipo("INATIVAR_AUTOR");
        opSistema.setAutor(autor);
        opSistema.setDataOperacao(Instant.now());
        opSistemaRepo.save(opSistema);

        List<Long> livroIds = opLivroRepo.findDistinctLivroIdsByAutorId(autorId);
        livroIds.forEach(this::recalcEstadoLivro);
    }

    // ===== NÚCLEO DO SISTEMA =====
    public void recalcEstadoLivro(Long livroId) {
        List<OperacaoLivro> operacoes = opLivroRepo.findByLivroIdOrderByDataOperacaoAsc(livroId);
        Livro livro = livroRepo.findById(livroId).orElseThrow();
        LivroEstado estado = new LivroEstado();

        for (OperacaoLivro op : operacoes) {
            switch (op.getTipo()) {
                case "REGISTRO":
                    aplicarRegistro(estado, op);
                    break;
                    
                case "APLICAR_AUTOR":
                    if (autorAtivoNaData(op.getAutor().getId(), op.getDataOperacao())) {
                        aplicarAutorOp(estado, op);
                    }
                    break;
                    
                case "APLICAR_PUB":
                    if (publicadoraAtivaNaData(op.getPublicadora().getId(), op.getDataOperacao())) {
                        aplicarPublicadoraOp(estado, op);
                    }
                    break;
                    
                case "ATUALIZAR_CAT":
                    aplicarAtualizacao(estado, op);
                    break;
            }
        }

        livro.setAnoPublicacao(estado.anoPublicacao);
        livro.setCategoria(estado.categoria);
        livro.setAutor(estado.autor);
        livro.setPublicadora(estado.publicadora);
        livroRepo.save(livro); // Atualização com verificação de versão
    }

    // ===== MÉTODOS AUXILIARES =====
    private void criarOperacaoLivro(String tipo, Livro livro, Autor autor, 
                                   Publicadora publicadora, Integer ano, String categoria) {
        OperacaoLivro op = new OperacaoLivro();
        op.setTipo(tipo);
        op.setLivro(livro);
        op.setAutor(autor);
        op.setPublicadora(publicadora);
        op.setAnoPublicacao(ano);
        op.setCategoria(categoria);
        op.setDataOperacao(Instant.now());
        opLivroRepo.save(op); // Salva com verificação de versão
    }

    private boolean autorAtivoNaData(Long autorId, Instant data) {
        return !opSistemaRepo.existsByTipoAndAutorIdAndDataOperacaoLessThanEqual(
            "INATIVAR_AUTOR", autorId, data);
    }

    private void aplicarRegistro(LivroEstado estado, OperacaoLivro op) {
        estado.anoPublicacao = op.getAnoPublicacao();
        estado.categoria = op.getCategoria();
        estado.autor = null;
        estado.publicadora = null;
    }

    private void aplicarAutorOp(LivroEstado estado, OperacaoLivro op) {
        estado.autor = op.getAutor();
        if (op.getCategoria() != null) estado.categoria = op.getCategoria();
        if (op.getAnoPublicacao() != null) estado.anoPublicacao = op.getAnoPublicacao();
    }

    // Classe interna para estado temporário
    private static class LivroEstado {
        Integer anoPublicacao;
        String categoria;
        Autor autor;
        Publicadora publicadora;
    }
}
```