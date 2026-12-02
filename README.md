Algoritmo Ejercicio1

Definir pm, pr, ram, cp, cr, cm, st, dt, bn, iva, iibb, total Como Real;
Definir cant Como Entero;

Escribir "Precio de placas madre:";
Leer pm;
Escribir "Cantidad de placas madre:";
Leer cp;

Escribir "Precio de procesadores:";
Leer pr;
Escribir "Cantidad de procesadores:";
Leer cr;

Escribir "Precio de memorias RAM:";
Leer ram;
Escribir "Cantidad de memorias RAM:";
Leer cm;

st = pm * cp + pr * cr + ram * cm;
cant = cp + cr + cm;
dt = 0;

Si cant > 10 Entonces
dt = st * 0.05;
FinSi

bn = st - dt;
iva = bn * 0.21;
iibb = (bn + iva) * 0.025;
total = bn + iva + iibb;

Escribir "Subtotal bruto:", st;
Escribir "Descuento:", dt;
Escribir "Base imponible:", bn;
Escribir "IVA:", iva;
Escribir "Percepcion IIBB:", iibb;
Escribir "Total a pagar:", total;

FinAlgoritmo





Algoritmo Ejercicio2

Definir km, vel, cons, cap, precio Como Real;
Definir litros, costo, tiempo Como Real;
Definir par, h, m Como Entero;

Escribir "Ingrese distancia:";
Leer km;
Escribir "Ingrese velocidad:";
Leer vel;
Escribir "Ingrese consumo:";
Leer cons;
Escribir "Ingrese capacidad del tanque:";
Leer cap;
Escribir "Ingrese precio del litro:";
Leer precio;

litros = km * cons / 100;
costo = litros * precio;
par = TRUNC(litros / cap);

tiempo = km / vel;
h = TRUNC(tiempo);
m = TRUNC((tiempo - h) * 60);

Escribir "Litros consumidos:", litros;
Escribir "Costo del viaje:", costo;
Escribir "Paradas:", par;
Escribir "Tiempo:", h, " horas y ", m, " minutos";

FinAlgoritmo





Algoritmo Ejercicio3

Definir ars, dolar, com, neto, pais, gan, total Como Real;
Definir usd, cambio Como Real;

Escribir "Ingrese monto en pesos:";
Leer ars;
Escribir "Ingrese cotizacion del dolar:";
Leer dolar;

com = ars * 0.03;
neto = ars - com;
pais = neto * 0.30;
gan = neto * 0.30;
total = neto + pais + gan;

usd = neto / dolar;
cambio = total / usd;

Escribir "Comision:", com;
Escribir "Impuesto PAIS:", pais;
Escribir "Percepcion ganancias:", gan;
Escribir "Dolares recibidos:", usd;
Escribir "Tipo de cambio efectivo:", cambio;

FinAlgoritmo





Algoritmo Ejercicio4

Definir n1, n2, n3, asis, prom Como Real;
Definir max, min Como Real;
Definir cond Como Caracter;

Escribir "Ingrese nota del parcial 1:";
Leer n1;
Escribir "Ingrese nota del parcial 2:";
Leer n2;
Escribir "Ingrese nota del trabajo:";
Leer n3;
Escribir "Ingrese asistencia:";
Leer asis;

prom = n1 * 0.30 + n2 * 0.30 + n3 * 0.40;

max = n1;
min = n1;

Si n2 > max Entonces
max = n2;
FinSi

Si n3 > max Entonces
max = n3;
FinSi

Si n2 < min Entonces
min = n2;
FinSi

Si n3 < min Entonces
min = n3;
FinSi

Si prom >= 7 Y asis >= 75 Entonces
cond = "Promocionado";
Sino
Si prom >= 4 Y asis >= 60 Entonces
cond = "Regular";
Sino
cond = "Libre";
FinSi
FinSi

Escribir "Nota maxima:", max;
Escribir "Nota minima:", min;
Escribir "Promedio:", prom;
Escribir "Condicion:", cond;

FinAlgoritmo




Algoritmo Ejercicio5

Definir d1, m1, a1, d2, m2, a2 Como Entero;
Definir f1, f2, dias, an, me, di Como Entero;

Escribir "Ingrese dia de nacimiento:";
Leer d1;
Escribir "Ingrese mes de nacimiento:";
Leer m1;
Escribir "Ingrese año de nacimiento:";
Leer a1;

Escribir "Ingrese dia actual:";
Leer d2;
Escribir "Ingrese mes actual:";
Leer m2;
Escribir "Ingrese año actual:";
Leer a2;

f1 = a1 * 365 + m1 * 30 + d1;
f2 = a2 * 365 + m2 * 30 + d2;

dias = f2 - f1;

an = TRUNC(dias / 365);
me = TRUNC((dias MOD 365) / 30);
di = (dias MOD 365) MOD 30;

Escribir "Edad:", an, " años, ", me, " meses y ", di, " dias";
Escribir "Total de dias:", dias;

FinAlgoritmo




Algoritmo Ejercicio6

Definir abono, gb, consumo, extra Como Real;
Definir exc, monto, rec, total Como Real;
Definir pago Como Entero;

Escribir "Ingrese costo del abono:";
Leer abono;
Escribir "Ingrese GB incluidos:";
Leer gb;
Escribir "Ingrese GB consumidos:";
Leer consumo;
Escribir "Ingrese valor por GB extra:";
Leer extra;
Escribir "Ingrese estado de pago (1 o 2):";
Leer pago;

exc = 0;
monto = 0;
rec = 0;

Si consumo > gb Entonces
exc = consumo - gb;
monto = exc * extra;
FinSi

total = abono + monto;

Si pago = 2 Entonces
rec = total * 0.12;
FinSi

total = total + rec;

Escribir "Cargo basico:", abono;
Escribir "GB excedentes:", exc;
Escribir "Monto por exceso:", monto;
Escribir "Recargo:", rec;
Escribir "Total a pagar:", total;

FinAlgoritmo




Algoritmo Ejercicio7

Definir ritmo, horas, merma Como Real;
Definir bruto, descarte, neto Como Real;
Definir cajas, palets, sobrantes, botellas Como Entero;

Escribir "Ingrese produccion por hora:";
Leer ritmo;
Escribir "Ingrese horas trabajadas:";
Leer horas;
Escribir "Ingrese porcentaje de mermas:";
Leer merma;

bruto = ritmo * horas;
descarte = bruto * merma / 100;
neto = TRUNC(bruto - descarte);

cajas = TRUNC(neto / 24);
palets = TRUNC(cajas / 12);
sobrantes = cajas MOD 12;
botellas = neto MOD 24;

Escribir "Botellas producidas:", bruto;
Escribir "Botellas descartadas:", descarte;
Escribir "Palets completos:", palets;
Escribir "Cajas sobrantes:", sobrantes;
Escribir "Botellas sueltas:", botellas;

FinAlgoritmo




Algoritmo Ejercicio8

Definir a, b, c, per, area Como Real;
Definir ang1, ang2, pi Como Real;

Escribir "Ingrese cateto A:";
Leer a;
Escribir "Ingrese cateto B:";
Leer b;

pi = 3.1416;

c = RC((a * a) + (b * b));
per = a + b + c;
area = (a * b) / 2;

ang1 = ATAN(a / b) * 180 / pi;
ang2 = 90 - ang1;

Escribir "Cateto A:", a;
Escribir "Cateto B:", b;
Escribir "Hipotenusa:", c;
Escribir "Perimetro:", per;
Escribir "Area:", area;
Escribir "Angulo 1:", ang1;
Escribir "Angulo 2:", ang2;
Escribir "Angulo recto: 90 grados";

FinAlgoritmo




Algoritmo Ejercicio9

Definir monto, total, variacion, cuota Como Real;
Definir pago Como Entero;

Escribir "Ingrese monto de compra:";
Leer monto;

Escribir "1. Efectivo";
Escribir "2. Debito";
Escribir "3. Credito en 1 pago";
Escribir "4. Credito en 3 cuotas";
Escribir "5. Credito en 6 cuotas";
Leer pago;

variacion = 0;
total = monto;

Si pago = 1 Entonces
variacion = monto * 0.15;
total = monto - variacion;
FinSi

Si pago = 2 Entonces
variacion = monto * 0.05;
total = monto - variacion;
FinSi

Si pago = 3 Entonces
total = monto;
FinSi

Si pago = 4 Entonces
variacion = monto * 0.10;
total = monto + variacion;
cuota = total / 3;
FinSi

Si pago = 5 Entonces
variacion = monto * 0.22;
total = monto + variacion;
cuota = total / 6;
FinSi

Escribir "Monto original:", monto;
Escribir "Descuento o recargo:", variacion;
Escribir "Total final:", total;

Si pago = 4 Entonces
Escribir "Valor de cada cuota:", cuota;
FinSi

Si pago = 5 Entonces
Escribir "Valor de cada cuota:", cuota;
FinSi

FinAlgoritmo




Algoritmo Ejercicio10

Definir bas, h50, h100, vh Como Real;
Definir ex50, ex100, bruto Como Real;
Definir jub, os, ley, ded, neto Como Real;

Escribir "Ingrese sueldo basico:";
Leer bas;
Escribir "Ingrese horas extras al 50%:";
Leer h50;
Escribir "Ingrese horas extras al 100%:";
Leer h100;

vh = bas / 160;

ex50 = h50 * vh * 1.5;
ex100 = h100 * vh * 2;

bruto = bas + ex50 + ex100;

jub = bruto * 0.11;
os = bruto * 0.03;
ley = bruto * 0.03;

ded = jub + os + ley;
neto = bruto - ded;

Escribir "Sueldo basico:", bas;
Escribir "Horas extras al 50%:", ex50;
Escribir "Horas extras al 100%:", ex100;
Escribir "Sueldo bruto:", bruto;
Escribir "Jubilacion:", jub;
Escribir "Obra social:", os;
Escribir "Ley 19.032:", ley;
Escribir "Total deducciones:", ded;
Escribir "Sueldo neto:", neto;

FinAlgoritmo




