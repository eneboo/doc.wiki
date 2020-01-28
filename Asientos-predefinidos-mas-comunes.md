Los asientos predefinidos son plantillas que te permiten de forma rapida rellenar aquellos asientos mas comunes para tu contabilidad. Lo encuentras en Area Financiera -> Principal -> Asientos predefinidos.

## Asientos Nominas 
* Debe
* Subcuenta >  Establecer> 64000000 (Sueldos y salarios)
* Importe > pedir
* Concepto > Establecer > "Pago Nomina"

* Haber
* Subcuenta> Establecer > 5720000000
* Importe > Cuadrar
* Concepto > Ultimo
* Documento > Ultimo

## Ingresos por Alquiler 
* Debe
* Subcuenta >  Establecer> 4400000000
* Importe > pedir  (Definir=Base)
* Concepto > Establecer > "Alquiler Local"
* Contrapartida > Establecer > 5720000000


## Comisión Bancaria por transferencia
El banco envía un cargo de la comisión por transferencia y añade el IVA.
La subsuenta 40000001 (Proveedores) corresponde al banco como Acreedor
La subcuenta 57200001 (Bancos) corresponde a la cuenta bancaria 

La segunda parte del asiento corresponde con el pago por Cuenta Bancaria

*Haber
* Subcuenta > Establecer 40000001
* Importe > Pedir (Definir= total)

*Debe
* Subcuenta > Establecer 62600000 (Gastos financieros)
* Importe > Calcular `total/1.21`

*Debe
* Subcuenta > Establecer 47200000 (IVA)
* Importe > Calcular `total/1.21*0.21`
* Contrapartida 40000001

*Debe
* Subcuenta > Establecer 40000001 
* Importe > Calcular `total` 

*Haber
* Subcuenta > Establecer 57200001 
* Importe > Cuadrar

