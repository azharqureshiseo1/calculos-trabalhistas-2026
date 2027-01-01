# Cálculos trabalhistas 2026 em JavaScript

Funções pequenas e sem dependências para calcular o **INSS**, o **IRRF** (com a redução da Lei 15.270/2025) e o valor líquido das **férias** e as parcelas do **seguro-desemprego** com as tabelas oficiais vigentes.

São as mesmas regras usadas nas calculadoras do [Calculadora do Brasil](https://calculadoradobrasil.com/): [calculadora de INSS 2026](https://calculadoradobrasil.com/calculadora-de-inss/), [calculadora de imposto de renda 2026](https://calculadoradobrasil.com/calculadora-de-imposto-de-renda/), [calculadora de férias 2026](https://calculadoradobrasil.com/calculadora-de-ferias/) e [calculadora de seguro-desemprego 2027](https://calculadoradobrasil.com/calculadora-seguro-desemprego/).

## INSS 2026 (progressivo)

```js
const FAIXAS_INSS = [[1621.00, 0.075], [2902.84, 0.09], [4354.27, 0.12], [8475.55, 0.14]];
const r2 = v => Math.round((v + 1e-9) * 100) / 100;

function inss(salario) {
  let total = 0, anterior = 0;
  for (const [limite, aliquota] of FAIXAS_INSS) {
    if (salario > anterior) total += (Math.min(salario, limite) - anterior) * aliquota;
    anterior = limite;
  }
  return r2(total); // teto: R$ 988,09
}
```

## IRRF 2026 com a redução da Lei 15.270/2025

```js
const TABELA_IR = [[2428.80, 0, 0], [2826.65, 0.075, 182.16], [3751.05, 0.15, 394.16],
                   [4664.68, 0.225, 675.49], [Infinity, 0.275, 908.73]];

function irrf(bruto, valorInss, dependentes = 0) {
  const legal = valorInss + dependentes * 189.59;
  const deducao = Math.max(legal, 607.20);            // desconto simplificado se for melhor
  const base = Math.max(0, bruto - deducao);
  const [, aliq, parcela] = TABELA_IR.find(([lim]) => base <= lim);
  const imposto = r2(Math.max(0, base * aliq - parcela));
  let reducao = 0;                                     // redução calculada sobre o bruto
  if (bruto <= 5000) reducao = Math.min(312.89, imposto);
  else if (bruto <= 7350) reducao = Math.max(0, 978.62 - 0.133145 * bruto);
  return r2(imposto - Math.min(r2(reducao), imposto));
}
```

## Férias líquidas

```js
function ferias(salario, dias = 30, venderUmTerco = false, dependentes = 0) {
  const vendidos = venderUmTerco ? Math.floor(dias / 3) : 0;
  const gozados = dias - vendidos, dia = salario / 30;
  const bruto = r2(dia * gozados * 4 / 3);             // férias + 1/3
  const abono = r2(dia * vendidos * 4 / 3);            // abono + 1/3, sem INSS e IR
  const i = inss(bruto), ir = irrf(bruto, i, dependentes);
  return { bruto, abono, inss: i, irrf: ir, liquido: r2(bruto - i - ir + abono) };
}
```

## Seguro-desemprego (parcela e número de parcelas)

O piso acompanha o salário mínimo de 2027 (R$ 1.743). As faixas são as da tabela vigente do Ministério do Trabalho.

```js
function seguroDesemprego(salarios, meses, solicitacao = 1) {
  const s = salarios.filter(v => v > 0);
  const media = s.reduce((a, b) => a + b, 0) / s.length;        // média dos últimos 3 meses
  let parcela = media <= 2222.17 ? media * 0.8
              : media <= 3703.99 ? (media - 2222.17) * 0.5 + 1777.74
              : 2518.65;                                          // teto
  parcela = Math.max(r2(parcela), 1743);                          // piso = salário mínimo 2027
  const minimo = { 1: 12, 2: 9, 3: 6 }[Math.min(solicitacao, 3)];
  const n = meses < minimo ? 0 : meses >= 24 ? 5 : meses >= 12 ? 4 : 3;
  return { parcela, parcelas: n, total: r2(parcela * n) };
}
```

## Exemplos conferidos

| Caso | Resultado |
|---|---|
| `inss(3000)` | 248,60 |
| `inss(5000)` | 501,51 |
| `irrf(6000, inss(6000))` | 385,10 (sem a redução seria 564,85) |
| `ferias(3000).liquido` | 3.631,40 |
| `ferias(3000, 30, true).liquido` | 3.784,31 |
| `seguroDesemprego([3000, 3000, 3000], 18)` | 2.166,66 × 4 = 8.666,64 |

Para usar sem programar, acesse as calculadoras online: [salário líquido](https://calculadoradobrasil.com/calculadora-de-salario-liquido/), [rescisão](https://calculadoradobrasil.com/calculadora-de-rescisao/) e [horas semanais](https://calculadoradobrasil.com/calculadora-de-horas-semanais/).

Os valores são estimativas com base nas tabelas de 2026 e não substituem a folha de pagamento da empresa. Licença MIT.
