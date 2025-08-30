

```
deudas-app/
 ├── prisma/                     # Configuración de Prisma (ORM)
 │    └── schema.prisma          # Modelo de datos y migraciones
 ├── src/                        # Código principal de la aplicación
 │   ├── index.ts                # Punto de entrada, arranca el servidor
 │   ├── app.ts                  # Configuración principal de Express
 │   ├── routes/                 # Definición de rutas HTTP
 │   │    ├── auth.routes.ts     # Rutas de autenticación
 │   │    └── debt.routes.ts     # Rutas de deudas
 │   ├── controllers/            # Controladores (reciben la request)
 │   │    ├── auth.controller.ts # Lógica de login/registro
 │   │    └── debt.controller.ts # Lógica de deudas (crear, listar, borrar)
 │   ├── services/               # Servicios (reglas de negocio)
 │   │    ├── user.service.ts    # Funciones relacionadas a usuarios
 │   │    └── debt.service.ts    # Funciones relacionadas a deudas
 │   ├── middleware/             # Middleware de Express
 │   │    ├── auth.middleware.ts # Verificación de JWT
 │   │    └── validation.middleware.ts # Validaciones
 │   ├── lib/                    # Utilidades y librerías propias
 │   │    ├── cache.ts           # Cache con Redis
 │   │    └── error.ts           # Manejo de errores custom
 │   ├── types/                  # Tipos de TypeScript
 │   └── tests/                  # (opcional) pruebas unitarias/integración
 ├── package.json                # Dependencias del proyecto
 └── tsconfig.json               # Configuración de TypeScript
```