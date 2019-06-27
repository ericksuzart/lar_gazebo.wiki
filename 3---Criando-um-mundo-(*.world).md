# Criando um mundo (.world)

O elemento world encapsula uma descrição do mundo inteiro, incluindo: modelos, cena, física, articulações e plugins. Os mundos (worlds) geralmente são incluído nos pacotes na pasta `worlds`, arquivos "world" são salvos como extensão `*.world`, e são definidos em `xml` e `sdf`. Podemos ter múltiplos  mundos existindo em um único arquivo `sdf`.

O nosso pacote, após a adição de nosso arquivo `.world` ficará como na figura abaixo:

![Organização do workspace](https://drive.google.com/uc?export=view&id=1O0PgE1UTaN2HpzyvzU-N7Xi83Tebi5H8)

Pode-se criar um mundo inserindo cada modelo e suas especificações em uma tag `<world>` ou incluindo os modelos através do comando `<include>`, que é uma melhor prática pois assim você mantêm e gerencia cada modelo individualmente, não tendo que atualizar cada model/world que por ventura utilize desse objeto. Note que quando utilizamos a tag `<include>` devemos definir nosso objeto externamente.

Aqui segue um exemplo comentado utilizando ambas abordagens:

```xml
<?xml version="1.0"?>

<sdf version='1.6'>
  <world name='default'>
<!-- Aqui definimos as propriedades do modelo ground_plane diretamente no world -->
    <model name='ground_plane'>
      <static>1</static>
      <link name='link'>
        <collision name='collision'>
          <geometry>
            <plane>
              <normal>0 0 1</normal>
              <size>100 100</size>
            </plane>
          </geometry>
          <surface>
            <friction>
              <ode>
                <mu>100</mu>
                <mu2>50</mu2>
              </ode>
              <torsional>
                <ode/>
              </torsional>
            </friction>
            <contact>
              <ode/>
            </contact>
            <bounce/>
          </surface>
          <max_contacts>10</max_contacts>
        </collision>
        <visual name='visual'>
          <cast_shadows>0</cast_shadows>
          <geometry>
            <plane>
              <normal>0 0 1</normal>
              <size>100 100</size>
            </plane>
          </geometry>
          <material>
            <script>
              <uri>file://media/materials/scripts/gazebo.material</uri>
              <name>Gazebo/Grey</name>
            </script>
          </material>
        </visual>
        <self_collide>0</self_collide>
        <kinematic>0</kinematic>
        <gravity>1</gravity>
      </link>
    </model>

    <gravity>0 0 -9.8</gravity> <!-- O vetor gravitacional em m/s², expresso em um quadro de coordenadas definido pela tag spherical_coordinates-->
    <magnetic_field>6e-06 2.3e-05 -4.2e-05</magnetic_field> <!-- O vetor magnético em Tesla, expresso em uma estrutura de coordenadas definida pela tag spherical_coordinates -->
    <atmosphere type='adiabatic'/> <!-- A tag de atmosfera especifica o tipo e as propriedades do modelo de atmosfera. Type = O tipo do motor da atmosfera -->

    <physics name='default_physics' default='0' type='ode'> <!-- Especifica o tipo e as propriedades do motor de dinâmica (dynamics engine) -->
      <max_step_size>0.01</max_step_size>
      <real_time_factor>1</real_time_factor>
      <real_time_update_rate>100</real_time_update_rate>
    </physics>

    <scene> <!-- Especifica a aparência do ambiente. -->
      <ambient>0.4 0.4 0.4 1</ambient>
      <background>0.7 0.7 0.7 1</background>
      <shadows>0</shadows>
    </scene>

    <spherical_coordinates>
      <surface_model>EARTH_WGS84</surface_model> <!-- Nome do modelo de superfície planetária, usado para determinar a altitude da superfície em uma dada latitude e longitude.O padrão é um modelo elipsoide da terra baseado no padrão WGS-84. Ele é usado na implementação do sensor GPS do Gazebo -->
      <latitude_deg>0</latitude_deg>
      <longitude_deg>0</longitude_deg>
      <elevation>0</elevation>
      <heading_deg>0</heading_deg>
    </spherical_coordinates>

<!-- Modelos incluídos externamente através da tag <include>. Podemos repetir modelos, porém cada repetição deve ter um nome único no mundo -->
    <model name='lar_floor'>
      <include>
        <uri> model://lar_floor</uri>
        <name> floor </name>
        <static>1</static>
      </include>
    </model>

    <model name='lar_walls'>
      <include>
        <uri> model://lar_walls</uri>
        <name> walls </name>
        <static>1</static>
      </include>
    </model>

    <model name='lar_shelf'>
      <include>
        <uri> model://lar_shelf</uri>
        <name> shelf </name>
        <static>1</static>
      </include>
    </model>

    <model name='lar_wardrobe_0'>
      <include>
        <uri> model://lar_wardrobe</uri>
        <name> wardrobe_0 </name>
        <static>1</static>
      </include>
    </model>

    <model name='lar_wardrobe_1'>
      <include>
        <uri> model://lar_wardrobe</uri>
        <name> wardrobe_1 </name>
        <static>1</static>
      </include>
    </model>

    <gui fullscreen='0'>
      <camera name='user_camera'>
        <pose frame=''>5.11132 -5.72045 8.03755 0 0.771625 2.27118</pose> <!-- Define a posição inicial da câmera no Gazebo -->
        <view_controller>orbit</view_controller>
        <projection_type>perspective</projection_type> <!-- Define o tipo de projeção para a câmera. Valores válidos são "perspective" e "orthographic". -->
      </camera>
    </gui>

    <state world_name='default'> <!-- Define o estado inicial do mundo. Um mundo pode ter apenas um elemento de estado. world_name = nome do mundo em que este estado se aplica -->
      <sim_time>0 0</sim_time> <!-- Carimbo de hora da simulação do estado [segundos nanossegundos] -->
      <real_time>0 0</real_time> <!-- Carimbo em tempo real do estado [segundos nanossegundos] -->
      <wall_time>1557599149 362755975</wall_time> <!-- Carimbo de hora da parede do estado [segundos nanossegundos] -->
      <iterations>0</iterations> <!-- Número de iterações de simulação. -->


<!-- As tags <model> abaixo definel o estado inicial do objeto (posição, aceleração, velocidade etc.) dentro do mundo descrito. -->
      <model name='ground_plane'>
        <pose frame=''>0 0 0 0 -0 0</pose>
        <scale>1 1 1</scale>
        <link name='link'>
          <pose frame=''>0 0 0 0 -0 0</pose>
          <velocity>0 0 0 0 -0 0</velocity>
          <acceleration>0 0 0 0 -0 0</acceleration>
          <wrench>0 0 0 0 -0 0</wrench>
        </link>
      </model>

      <model name='lar_walls'>
        <pose frame=''>0 0 0 0 -0 0</pose>
        <scale>1 1 1</scale>
        <link name='link'>
          <pose frame=''>0 0 1.52 0 -0 0</pose>
          <velocity>0 0 0 0 -0 0</velocity>
          <acceleration>0 0 0 0 -0 0</acceleration>
          <wrench>0 0 0 0 -0 0</wrench>
        </link>
      </model>

      <model name='lar_floor'>
        <pose frame=''>0 -1.25 0 0 -0 0</pose>
        <scale>1 1 1</scale>
        <link name='floor'>
          <pose frame=''>0 -1.25 0 0 -0 0</pose>
          <velocity>0 0 0 0 -0 0</velocity>
          <acceleration>0 0 0 0 -0 0</acceleration>
          <wrench>0 0 0 0 -0 0</wrench>
        </link>
      </model>

      <model name='lar_shelf'>
        <pose frame=''>2.5 -4.35 0 0 0 1.57068</pose>
        <scale>1 1 1</scale>
        <link name='link'>
          <pose frame=''>2.5 -4.35 0 0 0 1.57068</pose>
          <velocity>0 0 0 0 -0 0</velocity>
          <acceleration>0 0 0 0 -0 0</acceleration>
          <wrench>0 0 0 0 -0 0</wrench>
        </link>
      </model>

      <model name='lar_wardrobe_0'>
        <pose frame=''>1.25 4.3 0 0 0 -1.57121</pose>
        <scale>1 1 1</scale>
        <link name='link'>
          <pose frame=''>1.25 4.3 0 0 0 -1.57121</pose>
          <velocity>0 0 0 0 -0 0</velocity>
          <acceleration>0 0 0 0 -0 0</acceleration>
          <wrench>0 0 0 0 -0 0</wrench>
        </link>
      </model>

      <model name='lar_wardrobe_1'>
        <pose frame=''>4.6 -1.9 0 0 0 3.14143</pose>
        <scale>1 1 1</scale>
        <link name='link'>
          <pose frame=''>4.6 -1.9 0 0 0 3.14143</pose>
          <velocity>0 0 0 0 -0 0</velocity>
          <acceleration>0 0 0 0 -0 0</acceleration>
          <wrench>0 0 0 0 -0 0</wrench>
        </link>
      </model>

      <light name='sun'>
        <pose frame=''>0 0 10 0 -0 0</pose>
      </light>
    </state>
  </world>
</sdf>
```

Para mais informações acesse o site do [SDFormat](http://sdformat.org/spec).
