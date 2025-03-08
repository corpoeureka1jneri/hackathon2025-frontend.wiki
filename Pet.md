## Pet properties :
- Name
- Health (5 max en la creación)
- Mood (0- 100)
- Hunger (0-100)
- Physical  ( sin limite )

| Atributo | Explicación                                                                                                                                                                                                                                                     |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Name     | Nombre de la mascota                                                                                                                                                                                                                                            |
| Health   | Representa el estado de vida de la mascota la cual inicia en 5 y dependiendo de las acciones puede perder 1 vida. Al llegar a 0 puntos la mascota desaparecerá<br>		- cada acción de entrenamiento que vaya a reducir su hambre o mood a 0 le restara 1 de vida |
| Mood     | Cada acción afectara el mood de forma positiva o negativa, dependiendo del mood algunas acciones darán mejores resultados que otras o no se efectuaran.                                                                                                         |
| Hunger   | El hambre bajara en 1 cada minuto en una cantidad aleatoria de 5-25, si el hambre llega a 0 la mascota perderá 1 de vida cada minuto que este en 0 de hambre                                                                                                    |
| Physical | Es una variable que definirá el estado de la mascota no tendrá mayor uso dentro de la prueba                                                                                                                                                                    |

En caso de la muerte de la mascota se debe mostrar esto y dar la opción de crear de nuevo