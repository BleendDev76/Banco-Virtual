# Banco Virtual

Sistema bancario por consola escrito en Python puro, sin dependencias externas. Simula
registro de usuarios, inicio de sesión, transferencias entre cuentas y retiro de dinero
con desglose de billetes.

## Funcionalidades

- **Registro** de usuarios con validación de contraseña (largo mínimo, al menos un
  número).
- **Inicio de sesión** con reintentos y mensajes de error.
- **Transferencias** entre usuarios registrados, con validación de saldo.
- **Retiro** de dinero con desglose automático de billetes de 20.000, 15.000, 10.000 y
  5.000, verificando que el cajero tenga stock.
- Menús con limpieza de pantalla y validación de entrada.

## Requisitos

- Python 3.8 o superior. Sin librerías externas.

## Ejecutar

```bash
python banco_virtual.py
```

## Estructura

Un solo archivo, `banco_virtual.py`, organizado por funciones:

| Función | Responsabilidad |
|---|---|
| `menu()` | Menú principal |
| `sistema()` | Enruta la opción elegida |
| `registro()` / `inicio_sesion()` | Alta y autenticación de usuarios |
| `sistema_cajero()` | Menú de operaciones bancarias |
| `transferir()` | Transferencia entre usuarios |
| `retiro()` | Retiro con desglose de billetes |
| `validar_clave()` | Reglas de contraseña |

## Notas

Los datos viven en memoria: al cerrar el programa se pierden usuarios y saldos. Es un
ejercicio de lógica y validación, no un sistema persistente.
