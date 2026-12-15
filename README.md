# Simulador De Gravidade 3D/2D

Simulação de gravitação N-corpos em Rust utilizando Macroquad.

## O que é? 

Uma simulação física que modela a atração gravitacional utilizando um modelo newtoniano entre múltiplos objetos, apresentando a distorção gerada pela gravidade em volta dos corpos usando a equação do paraboloide de Flamm.

## Features

- Cálculo de força gravitacional entre objetos.
- Colisão entre objetos (rebote alteravel).
- Colisão com bordas da tela.
- Câmera 3D movimentável com AWSD, e zoom com Q e E.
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

- `Objeto` - Struct que representa cada corpo na simulação.
- `desenhar()` - Desenha os corpos
- `calcular_gforce()` - Calcula força gravitacional
- `checar_colisao()` - Detecta colisões e retorna um Option<>
- `colisoes_paredes()` - Colisão com bordas
- `atualizar_pos() e acelerar()` - Integração numérica

## Autor

Guilherme Francisco Herrera

---
