Serviço para obtenção dos investimentos em tesouro direto.

a - Javascript

```javascript
const CeiService = require('cei-bot').CeiService;

const ceiService = new CeiService({
  login: 'username',
  password: 'password',
});

ceiService.getTreasureAsync().then(data => {
  console.log(JSON.stringify(data, null, 2));
});
```

b - TypeScript

```javascript
import { CeiService } from 'cei-bot';

const ceiService = new CeiService({
  login: 'username',
  password: 'password',
});

const data = await ceiService.getTreasureAsync();
console.log(JSON.stringify(data, null, 2));
```

## getTreasureAsync()

Retorna os dados dos investimentos em tesouro direto.

```javascript
const resuls = await ceiService.getTreasureAsync();
```

Resultado:

```javascript

[
  {
    "status": "S",
    "errors": [],
    "brokerName": "100 - Corretora 01",
    "brokerCode": "100",
    "treasureList": [
      {
        "Title": "Tesouro IPCA+ 2055",
        "maturity": "15/05/2055",
        "Extrato Analítico": "15.330,03",
        "invested": "19.204,41",
        "currentGross": "18.262,37",
        "currentNet": "10,80",
        "total": "0,00",
        "blocked": ""
      },
      {
        "Title": "Tesouro IPCA+ 2035",
        "maturity": "15/05/2035",
        "Extrato Analítico": "3.997,44",
        "invested": "4.133,27",
        "currentGross": "4.096,96",
        "currentNet": "3,14",
        "total": "0,00",
        "blocked": ""
      }
    ]
  },
  {
    "status": "N",
    "errors": [],
    "brokerName": "200 - Corretora 02",
    "brokerCode": "200",
    "treasureList": []
  },
  {
    "status": "N",
    "errors": [],
    "brokerName": "300 - Corretora 03",
    "brokerCode": "300",
    "treasureList": []
  },
]
```

- brokerName = Nome da corretora;

- brokerCode = Código da corretora;

- status = Situação do retorno que pode ser S para Sucesso, E para situação de erro e N para situação de resposta não encontrada. Quando S representa que obteve dados do CEI se N significa não existem informações para a corretora;

- errors = Lista de erros em formato de String;
- treasureList = Lista com todos os investimentos em tesouro direto;

## Treasure List

| Propriedade         | Tipo     | Descrição                                                               |
| ------------------- | -------- | ----------------------------------------------------------------------- |
| **Title**           | _String_ | Título do tesouro direto.                                               |
| **maturity**        | _String_ | Data de vencimento.                                                     |
| **invested**        | _Number_ | Valor investido.                                                        |
| **currentGross**    | _Number_ | Bruto total.                                                            |
| **currentNet**      | _Number_ | Líquido atual.                                                          |
| **total**           | _Number_ | Quatidade total comprado.                                               |
| **blocked**         | _Number_ | Quantidade bloqueada.                                                   |
