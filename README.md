Simulador de investimentos - FIIs

Planilha em Excel que simula aportes mensais em Fundos de Investimento Imobiliário (FIIs). Ela sugere como dividir o aporte conforme o perfil do investidor e projeta o patrimônio e os dividendos ao longo do tempo.

Funcionalidades
Seleção de perfil em lista suspensa: Conservador, Moderado ou Arrojado
Divisão automática do aporte mensal entre seis tipos de FII
Projeção do patrimônio acumulado para o prazo e a taxa informados
Estimativa de dividendos mensais
Cenários prontos para 2, 5, 10, 20 e 30 anos
Como usar
Baixe o arquivo PROJETO1_INVESTIMENTO.xlsx e abra no Microsoft Excel.
Na aba Plan1, preencha os campos:
Célula	Campo	Exemplo
D9	Perfil (lista suspensa)	Arrojado
D10	Salário (informativo)	R$ 5.000,00
D11	Valor investido por mês	R$ 1.500,00
D25	Rendimento da carteira (dividendos dos cenários)	1,00%
D29	Prazo em anos	5
D30	Taxa de rendimento mensal	1,08%
Confira a divisão do aporte, o patrimônio acumulado e os cenários.

O valor em D11 é digitado manualmente. A sugestão de 30% do salário é calculada à parte, em D26, a partir do salário informado em D24.

Distribuição por perfil
Tipo de FII	Conservador	Moderado	Arrojado
Papel	30%	32%	50%
Tijolo	50%	40%	10%
Híbrido	10%	8%	5%
FOFs	10%	10%	5%
Desenvolvimento	0%	5%	20%
Hotelaria	0%	5%	10%
Total	100%	100%	100%

Os percentuais ficam na aba Planilha1 e podem ser ajustados. Mantenha a soma de cada perfil em 100%.

Exemplo de resultado

Aporte de R$ 1.500,00 por mês, taxa de 1,08% ao mês e rendimento da carteira de 1% ao mês:

Prazo	Patrimônio acumulado	Dividendos mensais
2 anos	R$ 40.846,30	R$ 408,46
5 anos	R$ 125.706,03	R$ 1.257,06
10 anos	R$ 365.186,50	R$ 3.651,86
20 anos	R$ 1.690.573,49	R$ 16.905,73
30 anos	R$ 6.500.857,22	R$ 65.008,57
Como os cálculos funcionam
Cálculo	Fórmula
Percentual por tipo de FII	PROCV com a chave Perfil-Tipo
Valor por tipo de FII	aporte mensal × percentual
Patrimônio acumulado	VF(taxa; anos × 12; -aporte)
Dividendos (simulação principal)	patrimônio × taxa mensal (D30)
Dividendos (cenários)	patrimônio × rendimento da carteira (D25)
Recursos do Excel utilizados

PROCV · VF · Intervalos nomeados · Validação de dados

Aviso

Projeto com fins educacionais. As projeções consideram taxa constante e não descontam inflação, impostos ou custos. Rendimentos de FIIs variam e não são garantidos. Este material não é recomendação de investimento.
