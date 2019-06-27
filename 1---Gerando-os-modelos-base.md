# Gerando os modelos base

## Baixe modelos prontos

Caso não deseje criar você mesmo os objetos, você pode fazer o download de modelos disponíveis na internet. Existem [vários sites](https://www.hongkiat.com/blog/60-excellent-free-3d-model-websites/) que disponibilizam os objetos de forma gratuita, é importante frisar que o formato aceito pelo gazebo é o [collada](https://www.khronos.org/collada/) (*.dae*), então: os objetos que você baixar devem estar nesse formato.

## Obtenha as dimensões dos objetos desejados

Antes de você gerar o modelo 3d dos objetos que você deseja, é necessário saber as dimensões dos mesmos!

Para a construção dos modelos não hesite em fazer **todas** as medidas que achar necessárias, de cada um dos objetos desejados, utilizando de ferramenta de medição adequada.

## Gere os modelos tridimensionais

Com as dimensões de todos os objetos em mãos, é hora de fazer os modelos tridimensionais. Existem vários softwares que podem gerar este tipo de objeto, aqui utilizou-se o [SketchUp](https://www.sketchup.com/) para tal pois o mesmo se mostrou de fácil aprendizagem e consegue exportar de forma nativa os objetos modelados para a codificação [collada](https://www.khronos.org/collada/) que é o formato aceito pelo gazebo.

Além do SketchUp utilizou-se do [Blender](https://www.blender.org/)  para encontrar o centro de massa dos modelos de forma mais rápida (considere este [tutorial](https://www.youtube.com/watch?v=aP4sDyrRzpU&t=2s)). O Blender além de ser de código aberto funciona nativamente com o formato collada também porém, por ter muitas funcionalidades, sua curva de aprendizado é maior.

É importante que os modelos base estejam com a origem coincidindo com o centro de massa do objeto, pois isto é necessário para que o gazebo saiba onde fica o centro de massa do objeto para simular colisões.

---

## Modelos base criados para esse projeto

### Modelo da cadeira - lar_chair

![Imagem do modelo da cadeira](https://drive.google.com/uc?export=view&id=1AS7PQT092cZZe5j6jInK_cz61wszPaCE)

### Modelo do chão - lar_floor

![Imagem do modelo do chão](https://drive.google.com/uc?export=view&id=1mS8m5v0dF-4AEy2Frge3YwPMfCOOdDAx)

### Modelo do armário - lar_shelf

![Imagem do modelo do armário](https://drive.google.com/uc?export=view&id=1ym5uFSUjgCII1LkT3zWTF6z_gZfGShbx)

### Modelo da mesa redonda - lar_table_circular

![Imagem do modelo da mesa redonda](https://drive.google.com/uc?export=view&id=11EbaDZyDn0iVMBvR2ktsQFKKGAAjvpzl)

### Modelo da mesa maior - lar_table_great

![Imagem do modelo da mesa maior](https://drive.google.com/uc?export=view&id=1uYMqAb-IQTur-S-OqDsTyyaF6_p7MFqf)

### Modelo da mesa de computador - lar_table_pc

![Imagem do modelo da mesa de computador](https://drive.google.com/uc?export=view&id=1-tgTtsR2Z0gvaV-KugE7lAEtipuxN1hp)

### Modelo das paredes - lar_walls

![Imagem do modelo das paredes](https://drive.google.com/uc?export=view&id=1Q5g1JzyfavmE5CxIjIjVVo05GACJM5ha)

### Modelo do armário menor - lar_wardrobe

![Imagem do modelo do armário menor](https://drive.google.com/uc?export=view&id=1FD_XxtwVGcMffE2G54cdVszyVxpMUa6O)
