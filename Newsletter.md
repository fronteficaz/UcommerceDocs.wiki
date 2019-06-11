# Chamar o formulado do newsletter

Para chamar o formulario, bastar chamar do parametro.

```php
newsletter()->getNewsletterForm();
```

Com isso ele chamara um formulario completo com todos os campos e com e valores default.

Mas é permitido comfigurar o formulario completamente, definindo os valores e quais campo exibir.

## Para ocultar um dos campos

Para o cultar um dos campos, bastar usar iserir uma array com o argumento definindo como false.

```php
newsletter()->getNewsletterForm(array(
    'showname' => false, // isso ocultara o campo nome 
    'showemail' => true, // o valor default é true
    'nameLabel' => "Label do nome", // Isso você define o valor do campo Label nome do formulario, valor default é "Nome"
    'namePlaceholder' => "Placeholder do Nome", // Isso você define o valor da Placeholder do campo nome, valor default é "Insira seu nome"
    'emailLabel' => "Label do Email", // Isso você define o valor do campo Label email do formulario, valor default é "E-mail"
    'emailPlaceholder' => "Placeholder do Email", // Isso você define o valor da Placeholder do campo nome, o falor default é "Insira seu e-mail"
    'submitText' => "Texto do botão" // Isso define o valor do botão de envio do formulario, o valor default é "Enviar"
));
```

