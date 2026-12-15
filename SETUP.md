# Ligar o banco de dados (5 minutos)

O site precisa de um lugar na internet para guardar os dias, os votos, o local e os itens, senão cada aparelho só vê o que ele mesmo marcou (o aviso "Modo local" aparece no topo). Aqui usamos o Realtime Database do Firebase, que tem plano gratuito e atualiza ao vivo.

## 1. Criar o banco

1. Entre em https://console.firebase.google.com com sua conta Google.
2. **Criar projeto** (ou "Adicionar projeto"), dê um nome como `tropa-terere`. Pode desligar o Google Analytics.
3. No menu da esquerda: **Criação** (Build) > **Realtime Database** > **Criar banco de dados**.
4. Escolha a localização (qualquer uma serve) e **inicie no modo de teste**.
5. Copie a URL que aparece no topo da tela de dados. Ela termina em `firebaseio.com` ou `firebasedatabase.app`, por exemplo:
   `https://tropa-terere-default-rtdb.firebaseio.com`

## 2. Trocar as regras

O modo de teste libera tudo e **expira em 30 dias**. Troque agora, para não parar de funcionar:

1. Na aba **Regras** do Realtime Database, apague o que estiver lá e cole:

```json
{
  "rules": {
    ".read": true,
    "event": { ".write": true },
    "days": { ".write": true },
    "people": { ".write": true },
    "items": { ".write": true }
  }
}
```

2. Clique em **Publicar**.

Essas regras deixam qualquer pessoa com o link ler e escrever só nesses quatro lugares. Serve para um grupo de amigos. Quem conhecer a URL do banco também consegue mexer nos dados, então não coloque nada sensível no site.

## 3. Colocar a URL no site

1. No GitHub, abra o arquivo `index.html` e clique no lápis (editar).
2. Procure por `var FIREBASE_URL = '';` e cole a URL entre as aspas:

```js
var FIREBASE_URL = 'https://tropa-terere-default-rtdb.firebaseio.com';
```

3. **Commit changes**. Em um minuto o GitHub Pages atualiza.

Pronto: o aviso de "Modo local" some, o status no canto passa a mostrar **Ao vivo** e todo mundo vê as mudanças dos outros sem recarregar.

## Se algo não funcionar

- Status "Sem acesso aos dados": a URL está errada, ou as regras não foram publicadas.
- Toast "Não deu para salvar": as regras não liberam a escrita nos quatro lugares acima, ou o aparelho está sem internet.
- Para apagar tudo e recomeçar, apague os nós `days`, `people`, `items` e `event` no painel de dados do Firebase.
