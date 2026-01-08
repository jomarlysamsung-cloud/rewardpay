# Pay&Gift – RewardPay

Superapp fintech + marketing + mensajería + fidelización basada 100% en QR, IA, tarjetas virtuales dinámicas y recompensas automáticas.

## 🚀 Características

- **Pagos con QR**: Sistema de pagos instantáneos mediante códigos QR
- **Recompensas Automáticas**: Sistema de gifts y puntos basado en compras
- **IA Integrada**: Chat con IA y recomendaciones inteligentes
- **Tarjetas Virtuales**: Tarjetas virtuales dinámicas personalizables
- **Fidelización**: Sistema de membresías y seguimiento de negocios
- **Tiempo Real**: Notificaciones y chat en tiempo real con WebSockets

## 📋 Requisitos Previos

- Node.js 18+ 
- PostgreSQL (o base de datos compatible)
- Cuenta de Stripe (para pagos)
- API Key de OpenAI (para IA)

## 🛠️ Instalación

1. Clona el repositorio:
```bash
git clone <tu-repositorio>
cd proyecto-final
```

2. Instala las dependencias:
```bash
npm install
```

3. Configura las variables de entorno:
Crea un archivo `.env` en la raíz del proyecto:
```env
DATABASE_URL="postgresql://usuario:password@localhost:5432/paygift"
STRIPE_SECRET_KEY="sk_test_..."
STRIPE_WEBHOOK_SECRET="whsec_..."
OPENAI_API_KEY="sk-..."
JWT_SECRET="tu-secreto-jwt"
JWT_REFRESH_SECRET="tu-secreto-refresh"
FRONTEND_URL="http://localhost:3000"
NEXT_PUBLIC_API_URL="http://localhost:3000"
```

4. Configura la base de datos:
```bash
npx prisma generate
npx prisma migrate dev
```

5. Inicia el servidor de desarrollo:
```bash
npm run dev
```

La aplicación estará disponible en `http://localhost:3000`

## 📁 Estructura del Proyecto

```
proyecto-final/
├── dist/              # Backend compilado (Express/Node.js)
├── prisma/            # Schema y migraciones de Prisma
├── public/            # Archivos estáticos
├── src/               # Código fuente Next.js
│   ├── app/           # App Router de Next.js
│   ├── components/    # Componentes React
│   └── lib/           # Utilidades y helpers
├── next.config.js     # Configuración de Next.js
├── tailwind.config.js # Configuración de Tailwind CSS
├── tsconfig.json      # Configuración de TypeScript
└── package.json       # Dependencias y scripts
```

## 🚢 Despliegue en Vercel

1. Conecta tu repositorio a Vercel
2. Configura las variables de entorno en el dashboard de Vercel
3. Vercel detectará automáticamente Next.js y desplegará la aplicación

## 📝 Scripts Disponibles

- `npm run dev` - Inicia el servidor de desarrollo
- `npm run build` - Construye la aplicación para producción
- `npm run start` - Inicia el servidor de producción
- `npm run lint` - Ejecuta el linter
- `npm run prisma:generate` - Genera el cliente de Prisma
- `npm run prisma:migrate` - Ejecuta las migraciones
- `npm run prisma:studio` - Abre Prisma Studio

## 🔐 Seguridad

- Autenticación JWT con refresh tokens
- Validación de datos con Prisma
- Protección CSRF
- Variables de entorno para secretos

## 📄 Licencia

Este proyecto es privado y confidencial.

