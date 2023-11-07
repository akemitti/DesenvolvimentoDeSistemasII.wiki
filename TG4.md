# Modelos de interação com aplicação de padrões GRASP


**Controller:** Utilizamos um objeto controlador para lidar com todos os eventos de casos de uso, como fazer login, selecionar opções de menu, selecionar treinos, etc. Criamos o objeto UserController que lida com todas as operações relacionadas ao usuário, como fazer login, atualizar informações de conta, etc.

**Indirection:** Criamos o objeto intermediário TreinoService que atua como um mediador entre a camada de apresentação e a camada de domínio. O TreinoService é responsável por gerenciar todas as operações relacionadas a treinos, como criar, atualizar e excluir treinos.

**Creator:** Criamos o objeto TreinoFactory que é responsável por criar instâncias de objetos de treino com base nas informações de treino armazenadas em um objeto TreinoRepository.

![tg4](https://github.com/akemitti/DesenvolvimentoDeSistemasII/assets/141103573/46d0eaa7-15c5-494f-b248-e37a2ec219dd)
