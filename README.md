Perfeito! Aqui vai um passo a passo direto para rodar Laravel + React usando Vite.

1) Criar o projeto Laravel
composer create-project laravel/laravel laravel-react
cd laravel-react


Pré-requisitos: PHP 8.2+, Composer, Node 18+ e npm.

2) Instalar React e o plugin do Vite
npm install
npm install react react-dom
npm install -D @vitejs/plugin-react

3) Configurar o Vite

Edite vite.config.js (ou vite.config.ts se preferir) e deixe assim:

import { defineConfig } from 'vite'
import laravel from 'laravel-vite-plugin'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [
    laravel({
      input: ['resources/js/app.jsx'], // nosso entry React
      refresh: true,
    }),
    react(),
  ],
})

4) Criar o entry React

Crie resources/js/app.jsx:

import React from 'react'
import { createRoot } from 'react-dom/client'

function App() {
  return (
    <main style={{ padding: 24 }}>
      <h1>Laravel + React + Vite 🔥</h1>
      <p>Funcionando!</p>
    </main>
  )
}

const el = document.getElementById('app')
if (el) createRoot(el).render(<App />)

5) Referenciar no Blade

Use a view (pode ser a welcome ou crie resources/views/app.blade.php):

<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Laravel + React</title>
  @vite('resources/js/app.jsx')
</head>
<body>
  <div id="app"></div>
</body>
</html>


Se criou app.blade.php, aponte uma rota:

// routes/web.php
Route::get('/', fn () => view('app'));

6) Rodar em desenvolvimento

Em dois terminais:

php artisan serve --port=8000

npm run dev


Abra http://localhost:8000.

7) Build de produção
npm run build
php artisan optimize:clear


O plugin laravel-vite-plugin cuida das referências dos assets em produção.

Extras úteis

Com TypeScript:

npm i -D typescript @types/react @types/react-dom


Renomeie para app.tsx e atualize a entrada no vite.config.

Hot Module Replacement (HMR) com domínio local (ex.: Valet):

// vite.config.js
export default defineConfig({
  server: { host: true, hmr: { host: 'seu-dominio.test' } },
  plugins: [laravel({ input: ['resources/js/app.jsx'], refresh: true }), react()],
})


Autenticação pronta com React (opcional, via Breeze):

composer require laravel/breeze --dev
php artisan breeze:install react
php artisan migrate
npm install && npm run dev


(Isso gera layout, rotas e páginas React já integradas.)

Se quiser, no próximo passo eu te mostro como adicionar React Router, fetch de API e uma estrutura de pastas sugerida.