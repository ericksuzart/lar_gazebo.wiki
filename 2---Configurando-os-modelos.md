# Configurando os modelos

## Dentro de um pacote ROS

Primeiro crie o pacote ROS dentro de sua pasta de trabalho (workspace):

```bash
catkin_create_pkg my_package my_dependencies
```

Crie uma pasta para os modelos, dentro da pasta `src` do pacote, e, para facilitar a organização, crie uma pasta para cada modelo.

> para criar uma pasta pode-se utilizar o comando abaixo:

```bash
mkdir folder
```

Para cada modelo teremos de definir dois arquivos: `model.config` e `model.sdf`. Podemos também adicionar o arquivo do objeto 3d, no formato *collada* (.dae), para dar a forma de nosso modelo dentro da pasta `meshes`.

Ao final teremos a seguinte estrutura de organização:

![Organização dos arquivos](https://drive.google.com/uc?export=view&id=1jXx2HwD2A3IzrlmpRo5qfjjqmbVpOvhL)

## model.config

Aqui você deverá inserir informações sobre o modelo em questão. Abaixo segue-se o modelo de como esse tipo de arquivo deve ser feito.

```xml
<?xml version="1.0" ?>

<model>
    <name> nome_do_modelo </name>
    <!-- versão do modelo: -->
    <version> 1.0 </version>  
    <!-- Versão utilizada do padrão `sdf` e o nome do arquivo sdf que define o modelo: -->
    <sdf version = "1.6"> model.sdf </sdf>
    <author>
        <name>Nome do Autor</name>
        <email>autor@mail.com</email>
    </author>
    <description>
        Breve descrição do modelo em questão.
    </description>
</model>
```

## model.sdf

Um arquivo SDF pode consistir apenas em um modelo, um mundo ou conter muitos modelos.

Aqui você subdividirá em várias <*tags* > cada aspecto do seu modelo, vamos começar aqui pela tag `<sdf>` identificando que o arquivo está nesse formato, é dentro dela que irá ficar todas as demais *tags*.

Dentro da tag `<sdf>` definimos a tag `<model>` que define um robô completo ou qualquer outro objeto físico definindo os vários parâmetros relativos ao nosso objeto. Segue um exemplo comentado de um arquivo sdf que descreve o modelo de armário:

```xml
<?xml version="1.0" ?>
<sdf version='1.6'>
  <model name='nome_do_modelo'>
  <!-- name = Um nome exclusivo para o modelo, este nome não deve corresponder a outro modelo no mundo.  -->
    <link name='wardrobe'> <!-- Um link é uma parte física com inércia, colisão e propriedades visuais em um modelo. Um link DEVE estar vinculado a um modelo e pode existir vários links em um único modelo. -->
      <pose frame=''>0 0 0.585 0 -0 0</pose> <!-- Uma posição (x, y, z) e orientação (roll, pitch yaw). -->
      <inertial> <!-- As propriedades inerciais do link. -->
        <inertia> <!-- Matriz de inércia rotacional 3x3. Como a matriz de inércia rotacional é simétrica, apenas 6 elementos acima da diagonal desta matriz devem ser especificados aqui, usando os atributos ixx, ixy, ixz, iyy, iyz, izz.  -->
          <ixx>1</ixx>
          <ixy>0</ixy>
          <ixz>0</ixz>
          <iyy>1</iyy>
          <iyz>0</iyz>
          <izz>1</izz>
        </inertia>
        <mass>12</mass> <!-- Massa do corpo -->
        <pose frame=''>0 0 0 0 -0 0</pose>  <!-- Esta é a pose do referencial inercial, relativo ao referencial de referência do modelo. A origem do referencial inercial precisa estar no centro de gravidade. -->
      </inertial>
      <self_collide>0</self_collide> <!-- Se for verdade (1), o link pode colidir com outros links no modelo.-->
      <kinematic>0</kinematic> <!-- Se for verdade, o link é cinemático apenas. Só atua quando o modelo está em movimento -->
      <gravity>1</gravity> <!-- Se for verdade (1), o link é afetado pela gravidade. -->
      <visual name='visual'> <!-- As propriedades visuais do link. Este elemento especifica a forma do objeto (caixa, cilindro, etc.) para fins de visualização. -->
        <geometry> <!-- A forma do objeto visual -->
          <mesh> <!-- Forma de malha (3d design) -->
            <uri>model://lar_wardrobe/meshes/lar_wardrobe.dae</uri> <!-- Localização do arquivo de mesh -->
          </mesh>
        </geometry>
        <pose frame=''>0 0 0 0 -0 0</pose> <!-- Frame = Um quadro de referência para o qual uma pose é relativa. 
        pose = Uma posição (x, y, z) e orientação (roll, pitch yaw) em relação ao quadro especificado -->
        <cast_shadows>1</cast_shadows> <!-- Se for verdade (true ou 1), o visual lançará sombras. -->
        <transparency>0</transparency> <!-- A quantidade de transparência (0 = opaco, 1 = totalmente transparente) -->
        <material> <!-- O material do elemento visual. -->
          <shader type='vertex'>
            <normal_map>__default__</normal_map>
          </shader>
        </material>
      </visual>
      <collision name='collisions'> <!-- As propriedades de colisão de um link. Observe que isso pode ser diferente das propriedades visuais de um link, por exemplo, modelos de colisão mais simples são geralmente usados ​​para reduzir o tempo de computação. -->
        <laser_retro>0</laser_retro> <!-- Valor de intensidade devolvido pelo sensor laser -->
        <max_contacts>10</max_contacts> <!-- Número máximo de contatos permitidos entre duas entidades. Esse valor substitui o elemento max_contacts definido em física (utilizado em arquivos world). -->
        <pose frame=''>0 0 0 0 -0 0</pose>
        <geometry> <!-- A forma do objeto de colisão. -->
          <mesh> <!-- Forma de malha (3d design) -->
            <uri>model://lar_wardrobe/meshes/lar_wardrobe.dae</uri> <!-- Localização do arquivo de mesh -->
          </mesh>
        </geometry>
        <surface> <!-- Os parâmetros da superfície -->
          <friction>
            <ode> <!-- Parâmetros de contato da odometria -->
              <mu>1</mu> <!-- Coeficiente de atrito no intervalo de [0 - 1] -->
              <mu2>1</mu2> <!-- Segundo coeficiente de atrito no intervalo de [0 - 1] -->
              <fdir1>0 0 0</fdir1> <!-- 3-tupla especificando a direção de mu1 no referencial local de colisão. -->
              <slip1>0</slip1> <!-- Força a direção de deslizamento dependente 1 no quadro local de colisão, entre o intervalo de [0 - 1] -->
              <slip2>0</slip2> <!-- Força a direção de deslizamento dependente 2 no quadro local de colisão, entre o intervalo de [0 - 1] -->
            </ode>
            <torsional> <!-- Parâmetros para atrito de torção -->
              <coefficient>1</coefficient> <!-- Coeficiente de atrito torcional, deve estar na faixa entre [0 - 1] -->
              <patch_radius>0</patch_radius> <!-- Raio da superfície do patch de contato. -->
              <surface_radius>0</surface_radius> <!-- Raio de superfície no ponto de contato. -->
              <use_patch_radius>1</use_patch_radius> <!-- Se este sinalizador for verdadeiro (1), o atrito torsional é calculado usando o parâmetro patch_radius. Se esse sinalizador estiver configurado como false (0), surface_radius (R) e contact_depth (d) serão usados ​​para calcular o raio da correção como sqrt(R * d) -->
              <ode> <!-- Parâmetros de atrito torcional para odometria -->
                <slip>0</slip> <!-- Força deslizamento dependente para atrito torsional, entre a faixa [0 - 1] -->
              </ode>
            </torsional>
          </friction> <!-- Coeficiente de atrito, deve estar no intervalo [0 - 1] -->
          <bounce>
            <restitution_coefficient>0</restitution_coefficient> <!-- Coeficiente de resistência da restituição, entre [0 - 1], onde 0 = sem saltos -->
            <threshold>1e+06</threshold> <!-- Velocidade de captura de rejeição de valores, abaixo da qual o coeficiente efetivo de restituição é 0. -->
          </bounce>
          <contact>
            <collide_without_contact>0</collide_without_contact> <!-- Atribua true (1) para desabilitar a geração de força de contato, enquanto ainda permite verificações de colisão e visualização de contato. -->
            <collide_without_contact_bitmask>1</collide_without_contact_bitmask> <!-- Bitmask (máscara de bit) para filtragem de colisão quando collide_without_contact está ativado -->
            <collide_bitmask>1</collide_bitmask> <!-- Bitmask para filtragem de colisão. Isso irá sobrescrever collide_without_contact -->
            <ode> <!-- Parâmetros de contato da odometria -->
              <soft_cfm>0</soft_cfm> <!-- Força de restrição suave de mistura -->
              <soft_erp>0.2</soft_erp> <!-- Parâmetro de redução de erro suave -->
              <kp>1e+13</kp> <!-- Coeficiente de rigidez equivalente dinamicamente para juntas de contato -->
              <kd>1</kd> <!-- Coeficiente de amortecimento equivalente dinamicamente para juntas de contato -->
              <max_vel>0.01</max_vel> <!-- Termo de truncamento de velocidade máxima de correção de contato. -->
              <min_depth>0</min_depth>
              <!-- Profundidade mínima permitida antes da aplicação do impulso de correção do contato -->
            </ode>
            <bullet>
              <split_impulse>1</split_impulse> <!-- Semelhante à implementação de ODEs max_vel. Veja http://bulletphysics.org/mediawiki-1.5.8/index.php/BtContactSolverInfo#Split_Impulse para mais informações -->
              <split_impulse_penetration_threshold>-0.01</split_impulse_penetration_threshold> <!-- Semelhante à implementação de ODEs max_vel. http://bulletphysics.org/mediawiki-1.5.8/index.php/BtContactSolverInfo#Split_Impulse para mais informações  -->
              <soft_cfm>0</soft_cfm> <!-- Força de restrição suave de mistura (soft constraint force mixing) -->
              <soft_erp>0.2</soft_erp> <!-- Parâmetro de redução de erro suave (soft error reduction parameter)-->
              <kp>1e+13</kp> <!-- Coeficiente de rigidez equivalente dinamicamente para juntas de contato -->
              <kd>1</kd> <!-- Coeficiente de amortecimento equivalente dinamicamente para juntas de contato -->
            </bullet>
          </contact>
        </surface>
      </collision>
    </link>
    <static>0</static> <!-- Se definido como true (1), o modelo é imovível. Caso contrário, o modelo é simulado no motor de física. -->
    <allow_auto_disable>1</allow_auto_disable> <!-- Permite que um modelo seja desabilitado automaticamente, o que significa que o mecanismo de física pode pular a atualização do modelo quando o modelo está em repouso.Este parâmetro é usado apenas por modelos sem juntas (joints). -->
  </model>
</sdf>

```

Podemos aninhar modelos utilizando a tag `<include>` evitando a repetição de código, isso nos ajuda a gerenciar melhor todos os modelos. Abaixo segue o exemplo do modelo `lar` que é apenas um modelo que aninha vários outros modelos dentro de si, a tag `<pose>` indica a localização relativa de cada modelo dentro do modelo `lar`:

```xml
<?xml version='1.0'?>
<sdf version='1.6'>
  <model name='lar'>
    <include>
      <uri> model://lar_walls</uri>
      <name> walls </name>
    </include>

    <include>
      <uri> model://lar_floor</uri>
      <name> floor </name> <!-- Substitui o nome do modelo incluído. -->
      <pose> 0 -1.250 0 0 -0 0</pose> <!-- Substitui a pose do modelo incluído. Uma posição e orientação no quadro de coordenadas global para o modelo. Posição (x, y, z) e rotação (roll, pitch yaw) no quadro de coordenadas global. -->
    </include>

    <include>
      <uri> model://lar_shelf</uri>
      <name> shelf </name>
      <pose> 2.5 -4.35 0 0 0 1.57068</pose>
    </include>

    <static>1</static>
    <allow_auto_disable>1</allow_auto_disable>
  </model>
</sdf>

```

Para mais informações acesse o site do [SDFormat](http://sdformat.org/spec).
