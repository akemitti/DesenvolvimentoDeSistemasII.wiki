# Cenário de negócio / Concepção:
## •	Tem como objetivo estabelecer uma visão comum e definir o escopo básico do projeto.
 O ponto de autoatendimento vem se tornando cada vez mais recorrente e necessário na atualidade, devido à sua praticidade e excelência na experiência do usuário. O ponto de autoatendimento OSS tem como objetivo melhorar a experiência dos usuários nas academias, permitindo que eles cadastrem seus dados, como objetivos na academia, peso, idade, altura e sexo. A partir da análise desses dados e estatísticas, podemos indicar os melhores caminhos para cada aluno.
Um problema comum nas academias é a falta de orientação correta, o que pode levar à desistência dos alunos. Com o ponto de autoatendimento OSS, os usuários têm acesso a informações precisas e personalizadas, o que pode ajudar a mantê-los motivados e comprometidos com seus objetivos.
Além disso, nossos pontos de autoatendimento também oferecem serviços como atualização de dados cadastrais, alteração de formas de pagamento, quitação de pagamentos pendentes e visualização de aulas disponíveis. Isso proporciona aos usuários uma experiência mais completa e satisfatória em nossas academias.

## Critérios de Qualidade:
 1.	Facilidade de uso: O produto deve ser fácil de usar e intuitivo para os clientes, permitindo que eles acessem facilmente as informações e serviços disponíveis.
 2.	Confiabilidade: O produto deve ser confiável e funcionar corretamente, sem falhas ou interrupções, para garantir uma experiência satisfatória para os clientes.
 3.	Eficiência: O produto deve ser eficiente na resolução de problemas, como a escala de funcionários em academias 24h, ajudando a otimizar o gerenciamento da academia.
 4.	Integração: O produto deve ser capaz de se integrar facilmente com outros sistemas, como GymPass e TotalPass, e ferramentas usados pela academia, para garantir uma experiência fluida e consistente para os clientes.
 5.	Satisfação do cliente: O produto deve atender às expectativas dos clientes e proporcionar uma experiência satisfatória, ajudando a fidelizar os clientes e aumentar a retenção.

# Modelo de Caso de Uso: 
## Casos de Uso por Ator

### Ator "Usuário":

1. Cadastrar Dados: O usuário pode inserir ou atualizar seus dados pessoais, como objetivos na academia, peso, idade, altura e sexo.
2. Visualizar Aulas Disponíveis: O usuário pode verificar as aulas disponíveis na academia.
3. Alterar Forma de Pagamento: O usuário pode alterar sua forma de pagamento atual.
4. Quitar Pagamentos Pendentes: O usuário pode pagar quaisquer pagamentos pendentes que possa ter.
5. Receber Recomendações Personalizadas: Com base nos dados do usuário e em suas interações anteriores com o sistema, o OSS pode fornecer recomendações personalizadas para ajudar o usuário a atingir seus objetivos na academia.
6. Reservar Aulas: O usuário pode reservar um lugar em uma das aulas disponíveis.
7. Cancelar Reservas de Aulas: O usuário pode cancelar uma reserva de aula que fez anteriormente.
8. Visualizar Histórico de Atividades: O usuário pode visualizar seu histórico de atividades na academia, como as aulas que frequentou e os serviços que utilizou.
9. Receber Notificações: O usuário pode receber notificações sobre novas aulas, alterações no horário das aulas, ofertas especiais e outros anúncios relevantes.

### Ator "Instrutor da Academia":

1. Gerenciar Aulas: O instrutor pode adicionar, remover ou modificar as aulas que oferece.
2. Visualizar Lista de Participantes: O instrutor pode visualizar a lista de usuários que reservaram suas aulas.
3. Enviar Notificações: O instrutor pode enviar notificações para os usuários sobre suas aulas, como mudanças no horário ou cancelamentos.

### Ator "Administrador da Academia":
1. Gerenciar Usuários: O administrador pode visualizar e gerenciar os dados dos usuários. Deve, também, poder criar, suspender ou excluir contas de usuário
2. Gerenciar Serviços: O administrador pode adicionar, remover ou modificar os serviços oferecidos pelo ponto de autoatendimento OSS.
3. Visualizar Relatórios: O administrador pode gerar e visualizar relatórios baseados nos dados dos usuários e nas interações dos usuários com o sistema.

### Ator "Administrador do Sistema":
1. Gerenciar Contas de Usuário: O administrador do sistema pode suspender ou excluir contas de usuário.
2. Monitorar o Sistema: O administrador do sistema pode monitorar o desempenho e a utilização do sistema OSS para garantir que ele esteja funcionando corretamente.
3. Atualizar o Sistema: O administrador do sistema pode instalar atualizações ou adicionar novos recursos ao sistema OSS.

## Caso de Uso resumido

### Ator "Usuário":
**Cadastrar Dados:**
1.	Sistema apresenta formulário inserção de dados do usuário;
2.	Usuário insere seus dados;
3.	Sistema recebe dados do usuário;

**Verificar aulas:**
1. Sistema mostra aulas disponíveis para o usuário;
2. Usuário visualiza aulas e escolhe uma de sua preferência 


**Alterar forma de pagamento: **
1. Usuário entra na página de finanças e altera o método do pagamento, conforme sua preferência.
2. Sistema muda pagamentos futuros para a forma de pagamento que o usuário escolheu

**Pagamentos Pendentes:**
1. Usuário pode acessar uma mensalidade pendente e realizar o pagamento 
2. Sistema recebe o pagamento e tira a mensalidade da lista de pendencia 

**Recomendações Personalizadas:**
1. Usuário responde perguntas para informar o sistema sobre suas preferências.
2. Sistema monta treino personalizado para o usuário e disponibiliza para ele acessar.

**Receber Recomendações Personalizadas:** 
1. Usuário entra na página de recomendações personalizadas
2. Sistema apresenta as recomendações criadas.
3. User escolhe um plano que se adeque a ele.

**Reservar Aulas:**
1. User acessa a aba de aulas.
2. Sistema retorna assunto da aula e horário da mesma.
3. User escolhe uma aula e horário para deixar sua vaga reservada.

**Cancelar Reservas de Aulas: **
1. User acessa as reservas feitas por ele
2. O sistema mostra todas as reservas realizadas.
3. O user escolhe a aula que deseja cancelar e realiza o cancelamento.

**Visualizar Histórico de Atividades:**
1. User acessa a aba de histórico.
2. Sistema devolve o histórico junto com um relátorio de evolução de Peso e carga usada por exercício.
3. O sistema mostra de maneira simplificada sua evolução, mantendo informações como peso e altura sensuradas até o usuário escolher ver.

**Receber Notificações: **
1. Usuário aceita o termo para receber notificações.
2. Sistema envia notificações de aulas, eventos e promoções da academia

### Ator "Instrutor da Academia":

**Gerenciar Aulas:**
1. Sistema abre menu de Aulas do instrutor (Adicionar, editar, excluir).
2. Instrutor seleciona adicionar aula.
3 sistema abre formulário de aulas.
4. instrutor preenche com os dados da nova aula.

**Visualizar lista de participantes:**
1. Sistema abre o menu de Aulas do instrutor
2. Instrutor clica para abrir lista de aulas
3. Sistema exibe lista de aulas.
4. Instrutor seleciona a aula desejada.
5. Abre lista de participantes + dados da aula.

**Enviar notificações:**
1. Instrutor abre sistema OSS.
2. Instrutor visualiza aulas e faz alterações.
3. Sistema envia notificações para os alunos inscritos.

### Ator "Administrador da Academia":

**Gerenciar Usuários**
1. Sistema abre menu do Administrador.
2. Adm seleciona Usuários
3. Sistema abre lista de usuários.
4. Adm pode cadastrar ou excluir usuários da lista.

**Visualizar relatórios**
1. Sistema abre menu do Administrador.
2. Adm seleciona Relatórios
3. Sistema abre formulário de Novo Relatório e Lista de Relatórios passados.
4. Adm visualiza com base nos dados de usuários e nas interações dos usuários com o sistema

**Gerenciar serviços**
1. Sistema abre menu do Administrador.
2. Adm seleciona Serviços
3. Sistema abre lista de Serviços disponibilizados na academia, com possibilidade de alterar descrições ou excluir.
4. Adm seleciona opção desejada. 

### Ator "Administrador do Sistema":

**Gerenciar contas de usuário**
1. Sistema abre menu do Administrador do Sistema.
2. Adm seleciona Usuários
3. Sistema abre lista de usuários.
4. Adm pode excluir usuários da lista.

**Atualizar o sistema**
1. Sistema abre menu do Administrador do Sistema.
2. o administrador do sistema instala a atualização recente
3. o administrador insere um novo recurso no sistema

**Monitorar o sistema**
1. Sistema abre menu do Administrador do Sistema.
2. o administrador monitora o desempenho do sistema OSS
3. o administrador monitora a utilização do sistema OSS
4. O administrador garante que o sistema esteja funcionando corretamente

[TG01.xlsx](https://github.com/akemitti/DesenvolvimentoDeSistemasII/files/12459341/TG01.xlsx)


## Diagrama de Caso de Uso

![Captura de Tela (22)](https://github.com/akemitti/DesenvolvimentoDeSistemasII/assets/141103573/6f233cd0-7d66-499e-8fef-d79a4116895c)

