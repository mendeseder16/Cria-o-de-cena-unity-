# Cria-o-de-cena-unity-

Para criar uma cena no Unity e publicá-la via WebGL, siga estes passos:

# 1. Preparação do Ambiente
   - Instale o Unity: Certifique-se de ter a versão mais recente do Unity instalada.
   - Crie um Novo Projeto: Escolha a opção "3D" ao criar um novo projeto.

# 2. Criação da Cena
   - Adicione um Terreno: Vá em `GameObject` > `3D Object` > `Terrain` para criar um terreno.
   - Personalize o Terreno: Use as ferramentas de pintura de terreno para adicionar árvores, grama e outras características.
   - Adicione Objetos: Insira objetos como cubos, esferas ou modelos 3D (você pode encontrar modelos gratuitos na Asset Store).

# 3. Composição da Cena
   - Arranjos de Objetos: Distribua os objetos de maneira harmônica. Use a regra dos terços para criar uma composição visualmente atraente.
   - Câmera: Ajuste a posição e o ângulo da câmera para capturar a melhor visão da cena.

# 4. Aplicação de Física
   - Componentes de Física: Adicione componentes como `Rigidbody` aos objetos que devem se mover ou interagir fisicamente.
     - Selecione o objeto > `Add Component` > `Rigidbody`.
   - Colisores: Certifique-se de que os objetos têm `Colliders` apropriados (como BoxCollider ou SphereCollider).

# 5. Iluminação e Ambiente
   - Adicione Luzes: Experimente com luzes diretas e ambiente (você pode usar `Directional Light` e `Point Light`).
   - Skybox: Mude a Skybox para um ambiente que combine com sua cena (Encontre em `Window` > `Rendering` > `Lighting` e use a aba de skybox).

# 6. Teste da Cena
   - Pressione `Play` para testar a interação e o comportamento físico na sua cena.

# 7. Publicação via WebGL
   - Vá em `File` > `Build Settings`.
   - Selecione `WebGL` e clique em `Switch Platform`.
   - Clique em `Build` e escolha um local para salvar os arquivos.
   - Depois de concluir, você terá uma pasta com o jogo que pode ser hospedado em um servidor Web.

# 8. Dicas Finais
   - Otimização: Certifique-se de que a cena está otimizada para desempenho no navegador.
   - Teste em Diferentes Navegadores: Após publicar, teste em vários navegadores para garantir a compatibilidade.

Seguindo esses passos, você deve ser capaz de criar uma cena envolvente e interativa no Unity e publicá-la com sucesso via WebGL. 
