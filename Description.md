# 🏦 Análisis de Préstamos 

## 📑 Introducción
LendingClub es una empresa estadounidense de préstamos entre pares (peer-to-peer), con sede en San Francisco, California. Fue el primer prestamista peer-to-peer en registrar sus ofertas como valores ante la Securities and Exchange Commission (SEC) y en ofrecer la comercialización de préstamos en un mercado secundario. LendingClub es la plataforma de préstamos entre pares más grande del mundo.

Resolver este estudio de caso nos permitirá entender cómo se abordan problemas reales de negocio utilizando Análisis Exploratorio de Datos (EDA) y Aprendizaje Automático. También desarrollaremos una comprensión básica de la analítica de riesgos en el sector bancario y financiero, y entenderemos cómo se usan los datos para minimizar el riesgo de pérdidas al prestar dinero a los clientes.

## 📝 Comprensión del Negocio
Trabajas para LendingClub, una empresa especializada en conceder diversos tipos de préstamos a clientes urbanos. Cuando la empresa recibe una solicitud de préstamo, debe tomar una decisión para aprobar el préstamo basada en el perfil del solicitante.

Existen dos tipos de riesgos asociados a la decisión del banco:
- Si el solicitante probablemente pagará el préstamo, rechazar el préstamo resulta en pérdida de negocio para la empresa.
- Si el solicitante probablemente no pagará el préstamo (es decir, es probable que incumpla), aprobar el préstamo puede causar una pérdida financiera para la empresa.

Los datos proporcionados contienen información sobre solicitantes pasados y si incumplieron o no con el pago del préstamo. El objetivo es identificar patrones que indiquen la probabilidad de incumplimiento, para tomar acciones tales como negar el préstamo, reducir el monto, o prestar (a solicitantes riesgosos) a una tasa de interés más alta.

Cuando una persona solicita un préstamo, la empresa puede tomar dos tipos de decisiones:
- Préstamo aceptado: Si la empresa aprueba el préstamo, existen tres posibles escenarios:
  - Pagado en su totalidad: El solicitante ha pagado completamente el principal e intereses.
  - En curso: El solicitante está pagando los plazos y el período del préstamo no ha terminado. Estos casos no se etiquetan como "incumplidos".
  - Cargado a pérdida: El solicitante no ha pagado los plazos por un período prolongado, incumpliendo el préstamo.
- Préstamo rechazado: La empresa rechazó el préstamo porque el solicitante no cumplía con los requisitos. No hay historial de transacciones para estos casos y no están presentes en el conjunto de datos.

## 🎯 Objetivos de Negocio
LendingClub es el mercado online de préstamos más grande, facilitando préstamos personales, comerciales y para procedimientos médicos. Los prestatarios pueden acceder fácilmente a préstamos con tasas de interés más bajas a través de una interfaz rápida en línea.

Como en muchas otras empresas de préstamos, prestar a solicitantes "riesgosos" es la mayor fuente de pérdida financiera (llamada pérdida crediticia). La pérdida crediticia es el dinero perdido cuando un prestatario no paga o se fuga con el dinero. En este caso, los clientes etiquetados como "cargado a pérdida" son los incumplidores.

Si se logra identificar estos solicitantes riesgosos, se pueden reducir dichos préstamos y con ello disminuir la pérdida crediticia. La identificación de estos solicitantes usando EDA y aprendizaje automático es el objetivo de este estudio de caso.

En otras palabras, la empresa quiere entender los factores determinantes (o variables conductoras) del incumplimiento del préstamo, es decir, las variables que son fuertes indicadores de incumplimiento. Esta información puede usarse para la gestión del portafolio y la evaluación del riesgo.

Para comprender mejor el dominio, se recomienda investigar de forma independiente sobre analítica de riesgos (entender los tipos de variables y su importancia es suficiente).