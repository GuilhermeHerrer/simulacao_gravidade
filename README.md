# Simulador De Gravidade 3D/2D

Simulação de gravitação N-corpos em Rust utilizando Macroquad.

<div align='center'>
  <img width="500" height="282" alt="gif_simulacao_grav" src="https://github.com/user-attachments/assets/a3748db9-316e-4dd0-bd0b-873b1a04da9a" />
</div>


## O que é? 

Uma simulação física que modela a atração gravitacional utilizando um modelo newtoniano entre múltiplos objetos, apresentando a distorção gerada pela gravidade em volta dos corpos usando a equação do paraboloide de Flamm.

## Features

- Cálculo de força gravitacional entre objetos.
- Colisão entre objetos (rebote alteravel).
- Colisão com bordas da tela.
- Câmera 3D movimentável o mouse (talvez seja necessário alterar o valor de suavização no código dependendo da DPI do mouse utilizado).
- Grid distorcivel pela massa dos objetos.

## Como rodar

### Pré-requisitos

- Rust 1.70+
- Cargo

### Instalação

```bash
git clone https://github.com/GuilhermeHerrer/simulacao_gravidade.git
```

### Execução

Para a execução, escolha um arquivo e use o seguinte código no terminal, substituindo o nome 'ALTERE AQUI' para o nome do arquivo escolhido
sem a extensão .rs.

```
cargo run --bin ALTERE AQUI
```

Lembre-se de estar dentro da pasta.

## Estrutura do código

### Versão 2D

- `Objeto` - Struct que representa cada corpo na simulação.
- `desenhar()` - Desenha os corpos.
- `calcular_gforce()` - Calcula força gravitacional.
- `checar_colisao()` - Detecta colisões e retorna um Option<>.
- `colisoes_paredes()` - Colisão com bordas.
- `atualizar_pos() e acelerar()` - Integração numérica.

### Versão 3D

- `Objeto` - Struct que representa cada corpo na simulação 3D.
- `CameraPos` - Struct com os métodos novo() e atualizar_camera_pos(), responsável pelo controle da câmera orbital em coordenadas esféricas (rotação com clique e arrasto do mouse e zoom pelo scroll).
- `desenhar_esfera()` - Desenha cada corpo em 3D ajustando sua coordenada Z conforme a curvatura local do espaço.
- `calcular_gforce()` - Calcula o vetor de aceleração gravitacional em 3D entre dois objetos.
- `checar_colisao()` - Detecta colisões entre as esferas e retorna as velocidades invertidas em um Option<>.
- `atualizar_pos() e acelerar()` - Integração numérica para atualizar velocidade e posição 3D dos corpos.
- `calcular_z()` - Calcula a distorção vertical total no ponto (x, y) somando a deformação gerada por cada corpo através da equação do paraboloide de Flamm.
- `desenhar_grid()` - Constrói e renderiza a malha 3D deformada conectando os pontos calculados por calcular_z().

## Autor

Guilherme Francisco Herrera

---
