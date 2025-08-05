# 💰 Sistema de Reembolso

Um sistema simples e intuitivo para gerenciar solicitações de reembolso de despesas, desenvolvido com JavaScript puro para fins de estudo e prática.

## 📋 Descrição

Este projeto é uma aplicação web que permite aos usuários cadastrar e gerenciar despesas para solicitação de reembolso. O sistema oferece uma interface limpa e responsiva, com funcionalidades para adicionar, visualizar e remover despesas, além de calcular automaticamente o total dos valores.

## ✨ Funcionalidades

- **Cadastro de Despesas**: Adicione despesas com nome, categoria e valor
- **Categorização**: Organize despesas por categorias (Alimentação, Hospedagem, Serviços, Transporte, Outros)
- **Formatação Automática**: Valores são formatados automaticamente no padrão brasileiro (R$)
- **Cálculo de Totais**: Soma automática de todas as despesas cadastradas
- **Remoção de Itens**: Remova despesas individualmente com um clique
- **Interface Responsiva**: Design adaptável para diferentes tamanhos de tela
- **Validação de Formulário**: Campos obrigatórios e validação de entrada

## 🛠️ Tecnologias Utilizadas

- **HTML5**: Estrutura semântica da aplicação
- **CSS3**: Estilização e responsividade
- **JavaScript (Vanilla)**: Lógica da aplicação e manipulação do DOM
- **Google Fonts**: Tipografia Open Sans

## 📁 Estrutura do Projeto

```
refund/
├── img/                    # Ícones SVG da aplicação
│   ├── accommodation.svg
│   ├── chevron-down.svg
│   ├── food.svg
│   ├── logo.svg
│   ├── others.svg
│   ├── remove.svg
│   ├── services.svg
│   └── transport.svg
├── index.html             # Página principal
├── styles.css             # Estilos da aplicação
├── scripts.js             # Lógica JavaScript
└── readme.md              # Documentação
```

## 🚀 Como Usar

### Instalação

1. Clone ou baixe este repositório
2. Abra o arquivo `index.html` em seu navegador
3. Não é necessário instalar dependências ou configurar servidor

### Uso da Aplicação

1. **Adicionar Despesa**:
   - Preencha o nome da despesa
   - Selecione a categoria apropriada
   - Digite o valor (será formatado automaticamente)
   - Clique em "Adicionar despesa"

2. **Visualizar Despesas**:
   - Todas as despesas aparecem na lista lateral
   - O total é calculado automaticamente
   - A quantidade de despesas é exibida

3. **Remover Despesa**:
   - Clique no ícone de lixeira ao lado da despesa desejada
   - A despesa será removida e os totais atualizados

## 💡 Funcionalidades Técnicas

### Formatação de Moeda
- Valores são formatados automaticamente no padrão brasileiro
- Suporte a entrada de valores em centavos
- Exibição formatada com símbolo R$ e separadores

### Manipulação do DOM
- Criação dinâmica de elementos HTML
- Event listeners para interações do usuário
- Atualização em tempo real dos totais

### Responsividade
- Design adaptável para desktop, tablet e mobile
- Layout flexível que se ajusta ao tamanho da tela
- Experiência otimizada em diferentes dispositivos

## 🎯 Objetivos de Aprendizado

Este projeto foi desenvolvido para praticar:

- **JavaScript Puro**: Manipulação do DOM, eventos, arrays e objetos
- **Formulários HTML**: Validação e captura de dados
- **CSS Flexbox**: Layout responsivo e moderno
- **Formatação de Dados**: Tratamento e formatação de valores monetários
- **UX/UI**: Interface intuitiva e feedback visual

## 📱 Compatibilidade

- ✅ Chrome (recomendado)
- ✅ Firefox
- ✅ Safari
- ✅ Edge
- ✅ Navegadores móveis

## 🤝 Contribuição

Este é um projeto de estudo, mas sugestões e melhorias são bem-vindas! Sinta-se à vontade para:

- Reportar bugs
- Sugerir novas funcionalidades
- Melhorar a documentação
- Otimizar o código

## 📄 Licença

Este projeto é de uso livre para fins educacionais.

---

**Desenvolvido com ❤️ para praticar JavaScript**
