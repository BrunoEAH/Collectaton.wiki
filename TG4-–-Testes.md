_Elabore os casos de teste para o método “calcularFatura” da classe “Calculadora” do projeto “faturaenergia” (disponibilizado no Moodle), utilizando uma técnica caixa-preta (critério mais adequado)._



**Casos de teste para o método "calcularFatura", da classe "Calculadora"**
<br>
![image](https://github.com/BrunoEAH/Collectaton/assets/111454984/1a95c47c-854c-4fc7-91b6-5995511ebd89)
<br>

Neste método, a entrada é a medição do mês, em quilowatt-hora, e o mês em que o cliente se encontra. A entrada relativa à medição do mês se encontra na segunda coluna e a entrada do mês se encontra na terceira coluna.
A saída deste método é o valor da fatura, o qual é calculado com a seguinte fórmula:

<br>
Valor da Fatura = (((valorTarifaBase * multiplicadorTarifa) * ValorMedicaoMes) * (1 - descontoConsumo));
 <br>

O valor do multiplicadorTarifa é definido conforme o mês e o descontoConsumo é definido conforme o valor da medição no mês.