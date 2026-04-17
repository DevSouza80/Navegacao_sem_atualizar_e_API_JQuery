# 📘 Estudo: Navegação sem Recarregar Página (AJAX com jQuery)

## 🚀 Sobre o Projeto

Este projeto tem como objetivo estudar e aplicar **navegação dinâmica sem recarregamento de página**, utilizando **AJAX com jQuery**. A ideia principal é simular o comportamento de uma **Single Page Application (SPA)** de forma simples, carregando conteúdos dinamicamente dentro de um container HTML.

---

## 🎯 Objetivos do Estudo

* Entender como funciona o **AJAX** na prática
* Aprender a interceptar eventos de clique com jQuery
* Carregar páginas HTML dinamicamente sem refresh
* Melhorar a experiência do usuário (UX)
* Trabalhar com callbacks como:

  * `beforeSend`
  * `success`
  * `error`

---

## 🧠 Conceitos Aprendidos

### 🔹 1. Interceptação de Cliques

Foi utilizado um evento de clique (`click`) nos links (`<a>`) para impedir o comportamento padrão de navegação:

```javascript
$('a').click(function(){
    var href = $(this).attr('href');
    return false;
});
```

👉 Isso evita que a página seja recarregada.

---

### 🔹 2. Requisição AJAX com jQuery

A navegação é feita usando o método:

```javascript
$.ajax({
    url: href
});
```

👉 Isso permite buscar o conteúdo de outra página sem sair da atual.

---

### 🔹 3. beforeSend (Antes da Requisição)

Executa uma ação antes da requisição iniciar:

```javascript
beforeSend: function(){
    console.log("Estamos chamando o beforeSend!");
}
```

📌 Pode ser usado para mostrar loading/spinner.

---

### 🔹 4. Tratamento de Erros

Captura falhas na requisição:

```javascript
error: function(jqXHR){
    if(jqXHR.statusText == 'Not Found'){
        console.log("Página não encontrada.");
    }
}
```

📌 Importante para melhorar a confiabilidade da aplicação.

---

### 🔹 5. Sucesso na Requisição

Quando a requisição funciona:

```javascript
success: function(data){
    $(data).appendTo('#container').fadeIn();
}
```

👉 Aqui o conteúdo retornado é inserido dinamicamente na página.

---

## 🧩 Estrutura do Projeto

```
📁 projeto
 ┣ 📄 index.html
 ┣ 📄 home.html
 ┣ 📄 contato.html
 ┣ 📄 sobre.html
 ┣ 📄 style.css
 ┗ 📄 functions.js
```

---

## ⚙️ Funcionamento Geral

1. O usuário clica em um link do menu
2. O JavaScript intercepta o clique
3. O AJAX busca o conteúdo da página
4. O conteúdo é inserido no `#container`
5. A página não recarrega

---

## 💡 Melhorias Futuras

* Implementar **loading animado**
* Adicionar **transições mais suaves**
* Trabalhar com **History API (pushState)** para mudar a URL
* Criar um sistema completo de SPA
* Cache de páginas para melhorar performance

---

## 📚 Tecnologias Utilizadas

* HTML5
* CSS3
* JavaScript
* jQuery (AJAX)

---

## 🧪 Conclusão

Esse estudo foi essencial para entender como funciona a navegação dinâmica em aplicações modernas. Mesmo utilizando uma biblioteca mais antiga como o jQuery, os conceitos aprendidos são fundamentais e aplicáveis em frameworks atuais como React, Vue e Angular.


