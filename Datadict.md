| Variable              | Descripción                                                                                             |
|-----------------------|-------------------------------------------------------------------------------------------------------------------|
| loan_amnt             | Monto listado del préstamo solicitado por el prestatario. Si en algún momento el departamento de crédito reduce el monto, se refleja en este valor. |
| term                  | Número de pagos del préstamo. Valores en meses: 36 o 60.                                                          |
| int_rate              | Tasa de interés del préstamo.                                                                                      |
| installment           | Pago mensual que debe realizar el prestatario si el préstamo es otorgado.                                         |
| grade                 | Calificación del préstamo asignada por LendingClub.                                                               |
| sub_grade             | Subcalificación del préstamo asignada por LendingClub.                                                            |
| emp_title             | Título del empleo proporcionado por el prestatario al solicitar el préstamo.                                       |
| emp_length            | Duración del empleo en años. Valores posibles entre 0 y 10, donde 0 significa menos de un año y 10 significa diez o más años. |
| home_ownership        | Estado de propiedad de vivienda proporcionado por el prestatario al registrarse o obtenido del reporte crediticio. Valores: RENT (alquiler), OWN (propia), MORTGAGE (hipoteca), OTHER (otro). |
| annual_inc            | Ingreso anual auto-reportado por el prestatario durante el registro.                                              |
| verification_status   | Indica si el ingreso fue verificado por LendingClub, no verificado, o si la fuente del ingreso fue verificada.     |
| issue_d               | Mes en el que se financió el préstamo.                                                                            |
| loan_status           | Estado actual del préstamo.                                                                                        |
| purpose               | Categoría del propósito del préstamo proporcionada por el prestatario.                                            |
| title                 | Título del préstamo proporcionado por el prestatario.                                                            |
| zip_code              | Los primeros 3 dígitos del código postal proporcionado por el prestatario en la solicitud.                        |
| addr_state            | Estado proporcionado por el prestatario en la solicitud de préstamo.                                              |
| dti                   | Ratio calculado usando los pagos mensuales totales de deuda del prestatario sobre sus obligaciones totales de deuda, excluyendo hipoteca y el préstamo solicitado, dividido por el ingreso mensual auto-reportado. |
| earliest_cr_line      | Mes en el que se abrió la línea de crédito más antigua reportada del prestatario.                                |
| open_acc              | Número de líneas de crédito abiertas en el historial crediticio del prestatario.                                  |
| pub_rec               | Número de registros públicos negativos.                                                                           |
| revol_bal             | Balance total de crédito revolvente.                                                                               |
| revol_util            | Tasa de utilización de línea revolvente, o la cantidad de crédito que el prestatario está usando respecto al crédito revolvente total disponible. |
| total_acc             | Número total de líneas de crédito en el historial crediticio actual del prestatario.                              |
| initial_list_status    | Estado inicial de listado del préstamo. Valores posibles: W, F.                                                   |
| application_type      | Indica si la solicitud es individual o conjunta con dos co-prestatarios.                                         |
| mort_acc              | Número de cuentas hipotecarias.                                                                                    |
| pub_rec_bankruptcies  | Número de bancarrotas registradas públicamente.                                                                  |
