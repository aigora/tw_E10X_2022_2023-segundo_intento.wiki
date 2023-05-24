## **Funcionamiento de la pantalla de energías**

Al igual que en la pantalla del menú, usaremos un _switch case_ para elegir entre las diferentes energías, siendo estas siete diferentes y estando enumeradas del 1 al 7.
```
switch (renovable)
  {
  case '1':
    sentencia_1;
    break;
  case '2':
    sentencia_2;
    break;
  case '3':
    sentencia_3;
    break;
  ...
  default:
    sentencia_n;
    break;
  }
```
Además podremos volver a la pantalla anterior pulsando una tecla, para ello usamos _if_ como podemos observar.
```
if(renovable=='a' || renovable=='A')//Para poder volver hacia atrás
{
	system("cls");
        break;
}
```