1. **Crie uma instância do `CeiService` passando com os seguintes parametros:**

- `login`: Usuário de entrada no CEI que pode ser o CPF ou CNPJ;
- `password`: Senha de acesso ao CEI;
- `settings`: Configurações para controle da interação com a página do CEI;

### a - Typescript

```javascript
import { CeiService } from 'cei-bot';

const ceiService = new CeiService({
  login: 'username',
  password: 'password',
});

(async () => {
  const data = await ceiService.getIncomeAsync();
  console.log(JSON.stringify(data, null, 2));
})();
```

### b - Javascript

```javascript
const CeiService = require('cei-bot').CeiService;

const ceiService = new CeiService({
  login: 'username',
  password: 'password',
});

ceiService.getIncomeAsync().then(data => {
  console.log(JSON.stringify(data, null, 2));
});
```

### c - Settings

```javascript
import { CeiService } from 'cei-bot';

const ceiService = new CeiService(
  {
    login: 'username',
    password: 'password',
  },
  {
    headless: false,
    delay: 200,
    timeout: 400,
  },
);

(async () => {
  const data = await ceiService.getIncomeAsync();
  console.log(JSON.stringify(data, null, 2));
})();
```