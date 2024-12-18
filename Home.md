# Domínio

* Domínio de negócio:  Sistema Público de Passageiros por Ônibus (SPPO) da cidade do Rio de Janeiro
  *  Envolve dados sobre ônibus, como linhas, itinerários, empresas e consórcios.
* Entidades e os processos: 
  * Entidades: Ônibus, Linha de Ônibus, Empresa, Consórcio, Itinerário, etc.
  * Atributos: Atributos relevantes dessas entidades, como número da linha, placa, nome da empresa, itinerário do ônibus, entre outros.
* Regras de Negócio: 
  * Cada linha de ônibus pode ter um ou mais ônibus associados a ela.
  * Um ônibus deve ter um itinerário válido.

# Contextos Delimitados (Bounded Contexts)

* Contexto de Ônibus: Gerenciar todos os dados relacionados aos ônibus, como linha, número de ordem, placa, empresa, consórcio e status.
  * Entidades: Ônibus, Linha, Consórcio, Empresa.
  * Regras de Negócio: Um ônibus pertence a uma linha, cada linha pode ter múltiplos ônibus, e um consórcio pode ser responsável por várias linhas.
* Contexto de Itinerário: Lida com as informações sobre as rotas e itinerários dos ônibus, ou seja, quais paradas um ônibus faz ao longo de uma linha específica.
  * Entidades: Itinerário, Parada, Horário.
  * Regras de Negócio: Um itinerário tem várias paradas, e o horário de cada parada pode ser alterado conforme a demanda ou a operação do sistema.

# Entidades e Agregados

* Entidades: São objetos que têm identidade própria e que podem mudar ao longo do tempo. No SPPO, exemplos de entidades incluem:
  * Ônibus: com atributos como numeroLinha, placa, empresa, status, etc.
  * Linha: com atributos como codigo, nome, itinerário, etc.
* Agregados: Um agregado é um conjunto de entidades que são tratadas como uma unidade para garantir a consistência do modelo de domínio. O ônibus pode ser um agregado, pois ele pode incluir informações sobre a linha, a empresa, e o consórcio ao qual pertence.
  * Exemplo de Agregado: O agregado Ônibus pode incluir entidades como Linha e Consórcio, mas as regras de consistência garantirão que o estado do ônibus e suas entidades relacionadas permaneçam válidos. Quando você atualiza um ônibus, pode precisar garantir que a linha e o consórcio associados ainda sejam válidos.

# Repositórios

No DDD, o repositório é responsável por persistir e recuperar agregados de forma transparente. O Spring Data JPA pode ser uma excelente ferramenta para isso, pois ele abstrai grande parte da complexidade de persistência e permite focar na lógica de negócio.

Exemplo de repositório para o agregado Ônibus:
public interface OnibusRepository extends JpaRepository<Onibus, Long> {
    List<Onibus> findByLinha(Linha linha);
    List<Onibus> findByEmpresa(Empresa empresa);
}

Isso permite que você recupere ônibus associados a uma linha ou a uma empresa diretamente, mantendo a consistência do modelo de domínio.

# Serviços de Domínio
No DDD, você pode ter serviços de domínio que encapsulam regras de negócios complexas e orquestram operações entre diferentes entidades ou agregados.

Exemplo de serviço de domínio para o contexto de Ônibus:

@Service
public class OnibusService {

    @Autowired
    private OnibusRepository onibusRepository;

    public Onibus criarOnibus(String numeroLinha, String placa, Empresa empresa, Consorcio consorcio) {
        // Validação de regras de negócio
        // Exemplo: Verificar se a linha já está registrada ou se o ônibus pode ser adicionado à empresa
        Onibus onibus = new Onibus(numeroLinha, placa, empresa, consorcio);
        return onibusRepository.save(onibus);
    }

    public List<Onibus> obterOnibusPorLinha(Linha linha) {
        return onibusRepository.findByLinha(linha);
    }

    // Mais métodos de regras de negócios específicas...
}
Os serviços de domínio são uma boa forma de centralizar a lógica de negócios complexa fora dos controladores e repositórios.

# Foco nas Regras de Negócio e na Linguagem Ubíqua
Uma das chaves para o sucesso do DDD é a criação de uma linguagem ubíqua. Isso significa que a terminologia usada no código (entidades, métodos, etc.) deve ser consistente com a linguagem usada pelos especialistas do domínio (os "stakeholders" do sistema). A equipe de desenvolvimento deve trabalhar de perto com o time de especialistas em transporte público para garantir que as definições e conceitos sejam compreendidos por todos.

Exemplo de terminologia:

Ônibus: Representa um veículo que opera dentro do sistema SPPO.
Linha: Representa uma rota de ônibus, com um número e um itinerário.
Consórcio: A organização que opera o transporte de várias linhas.
Itinerário: O conjunto de paradas que um ônibus segue durante o seu percurso.
Ao usar uma linguagem ubíqua, você garante que todos (desenvolvedores, testers, analistas, etc.) falem a mesma língua e entendam os conceitos centrais do sistema.

# Eventos de Domínio
Caso o sistema precise de eventos assíncronos, você pode incorporar o padrão de Eventos de Domínio no DDD. No SPPO-Service, um exemplo pode ser quando um ônibus muda de status ou é removido, gerando um evento que pode ser ouvido por outros microserviços para atualizar seus próprios dados.

Resumo e Aplicação do DDD no SPPO-Service
Bounded Contexts: Divida seu sistema em contextos bem delimitados, como "Ônibus" e "Itinerário". Isso ajudará a evitar sobrecarga de responsabilidades dentro de um único contexto.
Entidades e Agregados: Organize os dados em entidades e agregados para garantir consistência e regras de negócio.
Repositórios e Serviços de Domínio: Use repositórios para a persistência e serviços de domínio para encapsular regras de negócio.
Linguagem Ubíqua: Certifique-se de que todos no time utilizam a mesma terminologia, alinhada com o domínio.
Ao aplicar DDD, o SPPO-Service será uma aplicação mais coesa, com uma estrutura que reflete o domínio de negócios e facilita a manutenção, evolução e integração com outros sistemas no futuro.




