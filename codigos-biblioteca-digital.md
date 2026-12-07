# Entre Páginas — Código por arquivo

Crie os arquivos com os nomes indicados nos títulos, mantendo as subpastas. Na pasta do projeto, rode `npm install` e depois `npm run dev`. O npm gera o `package-lock.json` durante a instalação.

## `package.json`

```json
{
  "name": "biblioteca-digital",
  "version": "1.0.0",
  "description": "",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "type": "module",
  "dependencies": {
    "class-variance-authority": "^0.7.1",
    "cn": "^0.5.2",
    "lucide-react": "^1.88.0",
    "radix-ui": "^1.8.3",
    "react": "^18.3.1",
    "react-dom": "^18.3.1"
  },
  "private": true,
  "devDependencies": {
    "@tailwindcss/vite": "^4.3.5",
    "@vitejs/plugin-react": "^5.2.0",
    "shadcn": "^4.24.1",
    "tailwindcss": "^4.3.5",
    "tw-animate-css": "^1.4.0",
    "vite": "^7.3.8"
  }
}
```

## `index.html`

```html
<!doctype html>
<html lang="pt-BR">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta name="description" content="Catálogo da biblioteca Entre Páginas." />
    <title>Entre Páginas | Biblioteca Digital</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

## `vite.config.js`

```js
import { fileURLToPath } from 'node:url';
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import tailwindcss from '@tailwindcss/vite';

export default defineConfig({
  plugins: [react(), tailwindcss()],
  resolve: { alias: { '@': fileURLToPath(new URL('./src', import.meta.url)) } },
});
```

## `jsconfig.json`

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": { "@/*": ["./src/*"] }
  },
  "include": ["src"]
}
```

## `components.json`

```json
{
  "$schema": "https://ui.shadcn.com/schema.json",
  "style": "new-york",
  "rsc": false,
  "tsx": false,
  "tailwind": {
    "config": "",
    "css": "src/index.css",
    "baseColor": "neutral",
    "cssVariables": true,
    "prefix": ""
  },
  "iconLibrary": "lucide",
  "rtl": false,
  "aliases": {
    "components": "@/components",
    "utils": "@/lib/utils",
    "ui": "@/components/ui",
    "lib": "@/lib",
    "hooks": "@/hooks"
  },
  "registries": {}
}
```

## `.gitignore`

```text
node_modules/
dist/
.env*
```

## `src/main.jsx`

```jsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import App from './App.jsx';
import './index.css';

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <App />
  </StrictMode>,
);
```

## `src/index.css`

```css
@import "tailwindcss";
@import "tw-animate-css";
@import "shadcn/tailwind.css";
@custom-variant dark (&:where(.dark, .dark *));

@theme inline {
    --radius-sm: calc(var(--radius) - 4px);
    --radius-md: calc(var(--radius) - 2px);
    --radius-lg: var(--radius);
    --radius-xl: calc(var(--radius) + 4px);
    --radius-2xl: calc(var(--radius) + 8px);
    --radius-3xl: calc(var(--radius) + 12px);
    --radius-4xl: calc(var(--radius) + 16px);
    --color-background: var(--background);
    --color-foreground: var(--foreground);
    --color-card: var(--card);
    --color-card-foreground: var(--card-foreground);
    --color-popover: var(--popover);
    --color-popover-foreground: var(--popover-foreground);
    --color-primary: var(--primary);
    --color-primary-foreground: var(--primary-foreground);
    --color-secondary: var(--secondary);
    --color-secondary-foreground: var(--secondary-foreground);
    --color-muted: var(--muted);
    --color-muted-foreground: var(--muted-foreground);
    --color-accent: var(--accent);
    --color-accent-foreground: var(--accent-foreground);
    --color-destructive: var(--destructive);
    --color-border: var(--border);
    --color-input: var(--input);
    --color-ring: var(--ring);
    --color-chart-1: var(--chart-1);
    --color-chart-2: var(--chart-2);
    --color-chart-3: var(--chart-3);
    --color-chart-4: var(--chart-4);
    --color-chart-5: var(--chart-5);
    --color-sidebar: var(--sidebar);
    --color-sidebar-foreground: var(--sidebar-foreground);
    --color-sidebar-primary: var(--sidebar-primary);
    --color-sidebar-primary-foreground: var(--sidebar-primary-foreground);
    --color-sidebar-accent: var(--sidebar-accent);
    --color-sidebar-accent-foreground: var(--sidebar-accent-foreground);
    --color-sidebar-border: var(--sidebar-border);
    --color-sidebar-ring: var(--sidebar-ring);
}

:root {
    --radius: 0.625rem;
    --background: oklch(1 0 0);
    --foreground: oklch(0.145 0 0);
    --card: oklch(1 0 0);
    --card-foreground: oklch(0.145 0 0);
    --popover: oklch(1 0 0);
    --popover-foreground: oklch(0.145 0 0);
    --primary: oklch(0.205 0 0);
    --primary-foreground: oklch(0.985 0 0);
    --secondary: oklch(0.97 0 0);
    --secondary-foreground: oklch(0.205 0 0);
    --muted: oklch(0.97 0 0);
    --muted-foreground: oklch(0.556 0 0);
    --accent: oklch(0.97 0 0);
    --accent-foreground: oklch(0.205 0 0);
    --destructive: oklch(0.577 0.245 27.325);
    --border: oklch(0.922 0 0);
    --input: oklch(0.922 0 0);
    --ring: oklch(0.708 0 0);
    --chart-1: oklch(0.87 0 0);
    --chart-2: oklch(0.556 0 0);
    --chart-3: oklch(0.439 0 0);
    --chart-4: oklch(0.371 0 0);
    --chart-5: oklch(0.269 0 0);
    --sidebar: oklch(0.985 0 0);
    --sidebar-foreground: oklch(0.145 0 0);
    --sidebar-primary: oklch(0.205 0 0);
    --sidebar-primary-foreground: oklch(0.985 0 0);
    --sidebar-accent: oklch(0.97 0 0);
    --sidebar-accent-foreground: oklch(0.205 0 0);
    --sidebar-border: oklch(0.922 0 0);
    --sidebar-ring: oklch(0.708 0 0);
}

.dark {
    --background: oklch(0.145 0 0);
    --foreground: oklch(0.985 0 0);
    --card: oklch(0.205 0 0);
    --card-foreground: oklch(0.985 0 0);
    --popover: oklch(0.205 0 0);
    --popover-foreground: oklch(0.985 0 0);
    --primary: oklch(0.922 0 0);
    --primary-foreground: oklch(0.205 0 0);
    --secondary: oklch(0.269 0 0);
    --secondary-foreground: oklch(0.985 0 0);
    --muted: oklch(0.269 0 0);
    --muted-foreground: oklch(0.708 0 0);
    --accent: oklch(0.269 0 0);
    --accent-foreground: oklch(0.985 0 0);
    --destructive: oklch(0.704 0.191 22.216);
    --border: oklch(1 0 0 / 10%);
    --input: oklch(1 0 0 / 15%);
    --ring: oklch(0.556 0 0);
    --chart-1: oklch(0.87 0 0);
    --chart-2: oklch(0.556 0 0);
    --chart-3: oklch(0.439 0 0);
    --chart-4: oklch(0.371 0 0);
    --chart-5: oklch(0.269 0 0);
    --sidebar: oklch(0.205 0 0);
    --sidebar-foreground: oklch(0.985 0 0);
    --sidebar-primary: oklch(0.488 0.243 264.376);
    --sidebar-primary-foreground: oklch(0.985 0 0);
    --sidebar-accent: oklch(0.269 0 0);
    --sidebar-accent-foreground: oklch(0.985 0 0);
    --sidebar-border: oklch(1 0 0 / 10%);
    --sidebar-ring: oklch(0.556 0 0);
}

@layer base {
  * {
    @apply border-border outline-ring/50;
    }
  body {
    @apply bg-background text-foreground;
    }
}
```

## `src/App.jsx`

```jsx
import { useState } from 'react';
import Header from './components/Header.jsx';
import FilterBar from './components/FilterBar.jsx';
import BookGrid from './components/BookGrid.jsx';
import LoanPanel from './components/LoanPanel.jsx';
import ReservationForm from './components/ReservationForm.jsx';
import ActivityPanel from './components/ActivityPanel.jsx';
import Footer from './components/Footer.jsx';
import { books, genres } from './data/books.js';
import { emit } from './lib/eventBus.js';

export default function App() {
  const [activeGenre, setActiveGenre] = useState('Todos');
  const [loans, setLoans] = useState([]);
  const [dark, setDark] = useState(false);

  function changeGenre(genre) {
    if (genre === activeGenre) return;
    setActiveGenre(genre);
    emit(genre === 'Todos' ? 'Catálogo completo exibido.' : `Filtro aplicado: ${genre}.`);
  }

  function borrow(book) {
    if (!book.available || loans.some(({ id }) => id === book.id)) return;
    // O atualizador fica puro. O aviso é enviado só no clique.
    setLoans((previous) => (
      previous.some(({ id }) => id === book.id) ? previous : [...previous, book]
    ));
    emit(`Empréstimo de “${book.title}” registrado.`);
  }

  function returnBook(id) {
    const book = loans.find((loan) => loan.id === id);
    if (!book) return;
    setLoans((previous) => previous.filter((loan) => loan.id !== id));
    emit(`“${book.title}” foi devolvido.`);
  }

  return (
    <div className={dark ? 'dark' : ''}>
      <div className="min-h-svh bg-[#f5f0e5] text-[#252c25] dark:bg-[#191d18] dark:text-[#f6f1e6]">
        <Header loanCount={loans.length} dark={dark} onToggleTheme={() => setDark((previous) => !previous)} />
        <main className="mx-auto grid max-w-7xl items-start gap-7 px-4 py-7 sm:px-8 lg:grid-cols-[minmax(0,1fr)_19rem]">
          <section id="catalogo" aria-labelledby="catalog-title" className="min-w-0">
            <h1 id="catalog-title" className="font-serif text-4xl font-bold tracking-tight sm:text-5xl">Catálogo de livros</h1>
            <p className="mt-3 mb-6 text-sm text-stone-700 sm:text-base dark:text-stone-300">Escolha um gênero para encontrar sua próxima leitura.</p>
            <FilterBar genres={genres} activeGenre={activeGenre} onChange={changeGenre} />
            <BookGrid books={books} activeGenre={activeGenre} loans={loans} onBorrow={borrow} />
          </section>
          <aside className="grid min-w-0 gap-4" aria-label="Serviços da biblioteca">
            <LoanPanel loans={loans} onReturn={returnBook} />
            <ReservationForm books={books} />
            <ActivityPanel />
          </aside>
        </main>
        <Footer />
      </div>
    </div>
  );
}
```

## `src/data/books.js`

```js
export const genres = ['Todos', 'Clássico', 'Romance', 'História', 'Suspense', 'Fantasia', 'Ficção científica', 'Aventura'];

export const books = [
  { id: 1, title: 'A metamorfose', author: 'Franz Kafka', genre: 'Clássico', pages: 96, available: true },
  { id: 2, title: 'Quebrando o gelo', author: 'Hannah Grace', genre: 'Romance', pages: 368, available: true },
  { id: 3, title: 'Não é amor', author: 'Ali Hazelwood', genre: 'Romance', pages: 368, available: false },
  { id: 4, title: 'O ponto onde estamos', author: 'Paulo Miceli', genre: 'História', pages: 232, available: true },
  { id: 5, title: 'No meio-fio', author: 'Neir Ilelis', genre: 'Suspense', pages: 224, available: true },
  { id: 6, title: 'Cutelo e corvo', author: 'Brynne Weaver', genre: 'Romance', pages: 320, available: false },
  { id: 7, title: 'O hobbit', author: 'J. R. R. Tolkien', genre: 'Fantasia', pages: 336, available: true },
  { id: 8, title: 'Fahrenheit 451', author: 'Ray Bradbury', genre: 'Ficção científica', pages: 216, available: true },
  { id: 9, title: 'A ilha do tesouro', author: 'Robert Louis Stevenson', genre: 'Aventura', pages: 256, available: false },
  { id: 10, title: 'O pequeno príncipe', author: 'Antoine de Saint-Exupéry', genre: 'Clássico', pages: 96, available: true },
];
```

## `src/components/ActivityPanel.jsx`

```jsx
import { useEffect, useState } from 'react';
import { subscribe } from '@/lib/eventBus';

let nextActivityId = 0;

export default function ActivityPanel() {
  const [activity, setActivity] = useState([]);

  useEffect(() => {
    // O retorno de subscribe remove a inscrição ao desmontar o painel.
    return subscribe((message) => {
      const entry = { id: nextActivityId++, message };
      setActivity((previous) => [entry, ...previous].slice(0, 5));
    });
  }, []);

  return (
    <section aria-labelledby="activity-title" className="rounded-2xl border border-stone-300 bg-[#fffdf7] p-5 dark:border-neutral-700 dark:bg-[#262a23]">
      <h2 id="activity-title" className="font-serif text-2xl font-bold">Atividade recente</h2>
      <div className="mt-2 text-sm text-stone-700 dark:text-stone-300" aria-live="polite">
        {activity.length ? (
          <ul className="list-disc space-y-2 pl-5">
            {activity.map(({ id, message }) => <li key={id}>{message}</li>)}
          </ul>
        ) : (
          <p>Suas ações no catálogo aparecem aqui.</p>
        )}
      </div>
    </section>
  );
}
```

## `src/components/BookCard.jsx`

```jsx
import { useState } from 'react';
import { Button } from '@/components/ui/button';
import { Card } from '@/components/ui/card';
import { checkAvailability } from '@/lib/availability';
import { emit } from '@/lib/eventBus';

const coverColors = {
  Clássico: 'bg-[#455947]',
  Romance: 'bg-[#894d59]',
  História: 'bg-[#78583b]',
  Suspense: 'bg-[#4d526a]',
  Fantasia: 'bg-[#415d55]',
  'Ficção científica': 'bg-[#39576e]',
  Aventura: 'bg-[#825737]',
};

export default function BookCard({ book, isLoaned, onBorrow }) {
  const { title, author, genre, pages, available } = book;
  const canBorrow = available && !isLoaned;
  const [queryStatus, setQueryStatus] = useState('idle');

  async function handleConsult() {
    setQueryStatus('loading');
    await checkAvailability();
    setQueryStatus('done');
    emit(`Consulta concluída para “${title}”.`);
  }

  return (
    <Card className="group flex h-full gap-0 overflow-hidden border-[#ded4c2] bg-[#fffdf7] p-0 shadow-sm transition-shadow hover:shadow-md dark:border-neutral-700 dark:bg-[#262a23]">
      <div className={`flex h-32 items-center justify-center overflow-hidden ${coverColors[genre]}`} aria-hidden="true">
        <span className="grid h-23 w-16 place-items-center rounded-r-lg border border-white/45 border-l-4 bg-black/15 font-serif text-4xl text-white transition-transform motion-safe:group-hover:scale-110">
          {title[0]}
        </span>
      </div>
      <div className="flex flex-1 flex-col p-4">
        <p className="text-xs font-semibold text-[#3d5b48] dark:text-[#bdd9c3]">{genre}</p>
        <h2 className="mt-1 font-serif text-xl font-bold leading-tight">{title}</h2>
        <p className="mt-2 text-sm text-stone-600 dark:text-stone-300">{author} · {pages} páginas</p>
        <div className="mt-auto flex flex-wrap gap-2 pt-4">
          <Button type="button" size="sm" disabled={!canBorrow} onClick={() => onBorrow(book)}>
            {isLoaned ? 'Emprestado' : available ? 'Emprestar' : 'Indisponível'}
          </Button>
          <Button type="button" variant="outline" size="sm" disabled={queryStatus === 'loading'} onClick={handleConsult}>
            {queryStatus === 'loading' ? 'Consultando...' : 'Consultar disponibilidade'}
          </Button>
        </div>
        <p className="mt-2 text-sm text-stone-700 empty:mt-0 dark:text-stone-300" aria-live="polite">
          {queryStatus === 'done' && (canBorrow ? 'Disponível para empréstimo' : 'Indisponível no momento')}
        </p>
      </div>
    </Card>
  );
}
```

## `src/components/BookGrid.jsx`

```jsx
import BookCard from './BookCard.jsx';

export default function BookGrid({ books, activeGenre, loans, onBorrow }) {
  const visibleBooks = activeGenre === 'Todos' ? books : books.filter(({ genre }) => genre === activeGenre);

  return (
    <>
      <p className="mt-5 mb-3 text-sm text-stone-600 dark:text-stone-300" aria-live="polite">
        {visibleBooks.length} {visibleBooks.length === 1 ? 'livro' : 'livros'}
      </p>
      <div className="grid grid-cols-1 gap-4 sm:grid-cols-2 md:grid-cols-3">
        {visibleBooks.map((book) => (
          <BookCard key={book.id} book={book} isLoaned={loans.some(({ id }) => id === book.id)} onBorrow={onBorrow} />
        ))}
      </div>
    </>
  );
}
```

## `src/components/FilterBar.jsx`

```jsx
import { Button } from '@/components/ui/button';

export default function FilterBar({ genres, activeGenre, onChange }) {
  return (
    <div role="group" aria-label="Filtrar por gênero" className="flex flex-wrap gap-2">
      {genres.map((genre) => (
        <Button
          key={genre}
          type="button"
          size="sm"
          variant={genre === activeGenre ? 'default' : 'outline'}
          aria-pressed={genre === activeGenre}
          onClick={() => onChange(genre)}
        >
          {genre}
        </Button>
      ))}
    </div>
  );
}
```

## `src/components/Footer.jsx`

```jsx
export default function Footer() {
  return (
    <footer className="border-t border-[#dcd3c2] bg-[#fffcf5] dark:border-neutral-700 dark:bg-[#242821]">
      <div className="mx-auto flex max-w-7xl flex-col gap-4 px-4 py-7 text-sm sm:flex-row sm:items-center sm:justify-between sm:px-8">
        <p><strong>Entre Páginas</strong> · Segunda a sexta, das 8h às 18h</p>
        <nav className="flex flex-wrap gap-4" aria-label="Links do rodapé">
          <a href="#catalogo" className="underline-offset-4 hover:underline focus:underline">Catálogo</a>
          <a href="#reserva" className="underline-offset-4 hover:underline focus:underline">Reserva</a>
        </nav>
      </div>
    </footer>
  );
}
```

## `src/components/Header.jsx`

```jsx
import { Button } from '@/components/ui/button';

export default function Header({ loanCount, dark, onToggleTheme }) {
  return (
    <header className="border-b border-[#dcd3c2] bg-[#fffcf5] dark:border-neutral-700 dark:bg-[#242821]">
      <div className="mx-auto flex max-w-7xl flex-wrap items-center justify-between gap-3 px-4 py-4 sm:px-8">
        <a href="#catalogo" className="flex items-center gap-3 rounded focus:outline-2 focus:outline-offset-4">
          <span aria-hidden="true" className="grid size-10 place-items-center rounded-xl bg-[#29433a] font-serif text-lg text-white dark:bg-[#b8d7bd] dark:text-[#203126]">EP</span>
          <span>
            <span className="block font-serif text-xl font-bold leading-tight">Entre Páginas</span>
            <span className="hidden text-xs text-stone-600 sm:inline dark:text-stone-300">Biblioteca digital</span>
          </span>
        </a>
        <div className="flex flex-wrap items-center gap-2">
          <a href="#emprestimos" className="rounded-lg bg-[#e1ecdf] px-3 py-2 text-xs font-semibold text-[#244638] hover:bg-[#cadfcf] focus:outline-2 focus:outline-offset-2 dark:bg-[#354a3c] dark:text-[#dcefe0]">{`Empréstimos (${loanCount})`}</a>
          <Button type="button" variant="outline" size="sm" onClick={onToggleTheme} aria-pressed={dark}>
            {dark ? 'Tema claro' : 'Tema escuro'}
          </Button>
        </div>
      </div>
    </header>
  );
}
```

## `src/components/LoanPanel.jsx`

```jsx
import { Button } from '@/components/ui/button';

export default function LoanPanel({ loans, onReturn }) {
  return (
    <section id="emprestimos" aria-labelledby="loans-title" className="rounded-2xl border border-stone-300 bg-[#fffdf7] p-5 dark:border-neutral-700 dark:bg-[#262a23]">
      <h2 id="loans-title" className="font-serif text-2xl font-bold">Meus empréstimos</h2>
      {loans.length === 0 ? (
        <p className="mt-2 text-sm text-stone-600 dark:text-stone-300">Você ainda não pegou nenhum livro.</p>
      ) : (
        <ul className="mt-3 divide-y divide-stone-200 dark:divide-neutral-700">
          {loans.map(({ id, title }) => (
            <li key={id} className="flex items-center justify-between gap-3 py-2 text-sm">
              <span>{title}</span>
              <Button variant="outline" size="sm" type="button" onClick={() => onReturn(id)}>Devolver</Button>
            </li>
          ))}
        </ul>
      )}
    </section>
  );
}
```

## `src/components/ReservationForm.jsx`

```jsx
import { useState } from 'react';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { emit } from '@/lib/eventBus';

const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

export default function ReservationForm({ books }) {
  const [email, setEmail] = useState('');
  const [bookId, setBookId] = useState(String(books[0].id));
  const [feedback, setFeedback] = useState(null);

  function handleSubmit(event) {
    event.preventDefault();
    if (!emailPattern.test(email.trim())) {
      setFeedback({ error: true, message: 'Digite seu e-mail para continuar.' });
      return;
    }

    const book = books.find(({ id }) => String(id) === bookId);
    const message = `Reserva registrada para “${book.title}”.`;
    setFeedback({ error: false, message });
    setEmail('');
    emit(message);
  }

  return (
    <section id="reserva" aria-labelledby="reservation-title" className="rounded-2xl border border-stone-300 bg-[#fffdf7] p-5 dark:border-neutral-700 dark:bg-[#262a23]">
      <h2 id="reservation-title" className="font-serif text-2xl font-bold">Reservar um livro</h2>
      <p className="mt-2 text-sm text-stone-600 dark:text-stone-300">Escolha o título e informe seu e-mail para simular a reserva.</p>
      <form className="mt-4 grid gap-2" noValidate onSubmit={handleSubmit}>
        <label htmlFor="reservation-book" className="text-sm font-medium">Livro</label>
        <select id="reservation-book" className="w-full rounded-md border border-input bg-[#fffdf7] px-2 py-2 text-sm focus:outline-2 focus:outline-offset-2 dark:bg-[#262a23]" value={bookId} onChange={(event) => {
          setBookId(event.target.value);
          if (!feedback?.error) setFeedback(null);
        }}>
          {books.map(({ id, title }) => <option key={id} value={id}>{title}</option>)}
        </select>
        <label htmlFor="reservation-email" className="mt-2 text-sm font-medium">E-mail</label>
        <Input id="reservation-email" type="email" autoComplete="email" placeholder="nome@exemplo.com" value={email}
          aria-invalid={Boolean(feedback?.error)} aria-describedby={feedback?.error ? 'reservation-feedback' : undefined}
          className="hover:border-stone-500 focus:outline-2 focus:outline-offset-2"
          onChange={(event) => {
            const value = event.target.value;
            setEmail(value);
            if (!feedback?.error || emailPattern.test(value.trim())) setFeedback(null);
          }}
        />
        <Button className="mt-2 justify-self-start hover:opacity-90 focus:outline-2 focus:outline-offset-2" type="submit">Reservar</Button>
        <p id="reservation-feedback" aria-live="polite" className={`text-sm ${feedback?.error ? 'text-red-800 dark:text-red-300' : 'text-green-800 dark:text-green-300'}`}>
          {feedback?.message}
        </p>
      </form>
    </section>
  );
}
```

## `src/components/ui/button.jsx`

```jsx
import * as React from "react"
import { cva } from "class-variance-authority";
import { cn } from "cn"
import { Slot } from "radix-ui"

const buttonVariants = cva(
  "inline-flex shrink-0 items-center justify-center gap-2 rounded-md text-sm font-medium whitespace-nowrap transition-all outline-none focus-visible:border-ring focus-visible:ring-[3px] focus-visible:ring-ring/50 disabled:pointer-events-none disabled:opacity-50 aria-invalid:border-destructive aria-invalid:ring-destructive/20 dark:aria-invalid:ring-destructive/40 [&_svg]:pointer-events-none [&_svg]:shrink-0 [&_svg:not([class*='size-'])]:size-4",
  {
    variants: {
      variant: {
        default: "bg-primary text-primary-foreground hover:bg-primary/90",
        destructive:
          "bg-destructive text-white hover:bg-destructive/90 focus-visible:ring-destructive/20 dark:bg-destructive/60 dark:focus-visible:ring-destructive/40",
        outline:
          "border bg-background shadow-xs hover:bg-accent hover:text-accent-foreground dark:border-input dark:bg-input/30 dark:hover:bg-input/50",
        secondary:
          "bg-secondary text-secondary-foreground hover:bg-secondary/80",
        ghost:
          "hover:bg-accent hover:text-accent-foreground dark:hover:bg-accent/50",
        link: "text-primary underline-offset-4 hover:underline",
      },
      size: {
        default: "h-9 px-4 py-2 has-[>svg]:px-3",
        xs: "h-6 gap-1 rounded-md px-2 text-xs has-[>svg]:px-1.5 [&_svg:not([class*='size-'])]:size-3",
        sm: "h-8 gap-1.5 rounded-md px-3 has-[>svg]:px-2.5",
        lg: "h-10 rounded-md px-6 has-[>svg]:px-4",
        icon: "size-9",
        "icon-xs": "size-6 rounded-md [&_svg:not([class*='size-'])]:size-3",
        "icon-sm": "size-8",
        "icon-lg": "size-10",
      },
    },
    defaultVariants: {
      variant: "default",
      size: "default",
    },
  }
)

function Button({
  className,
  variant = "default",
  size = "default",
  asChild = false,
  ...props
}) {
  const Comp = asChild ? Slot.Root : "button"

  return (
    <Comp
      data-slot="button"
      data-variant={variant}
      data-size={size}
      className={cn(buttonVariants({ variant, size, className }))}
      {...props}
    />
  )
}

export { Button, buttonVariants }
```

## `src/components/ui/card.jsx`

```jsx
import * as React from "react"
import { cn } from "cn"

function Card({
  className,
  ...props
}) {
  return (
    <div
      data-slot="card"
      className={cn(
        "flex flex-col gap-6 rounded-xl border bg-card py-6 text-card-foreground shadow-sm",
        className
      )}
      {...props}
    />
  )
}

function CardHeader({
  className,
  ...props
}) {
  return (
    <div
      data-slot="card-header"
      className={cn(
        "@container/card-header grid auto-rows-min grid-rows-[auto_auto] items-start gap-2 px-6 has-data-[slot=card-action]:grid-cols-[1fr_auto] [.border-b]:pb-6",
        className
      )}
      {...props}
    />
  )
}

function CardTitle({
  className,
  ...props
}) {
  return (
    <div
      data-slot="card-title"
      className={cn("leading-none font-semibold", className)}
      {...props}
    />
  )
}

function CardDescription({
  className,
  ...props
}) {
  return (
    <div
      data-slot="card-description"
      className={cn("text-sm text-muted-foreground", className)}
      {...props}
    />
  )
}

function CardAction({
  className,
  ...props
}) {
  return (
    <div
      data-slot="card-action"
      className={cn(
        "col-start-2 row-span-2 row-start-1 self-start justify-self-end",
        className
      )}
      {...props}
    />
  )
}

function CardContent({
  className,
  ...props
}) {
  return (
    <div
      data-slot="card-content"
      className={cn("px-6", className)}
      {...props}
    />
  )
}

function CardFooter({
  className,
  ...props
}) {
  return (
    <div
      data-slot="card-footer"
      className={cn("flex items-center px-6 [.border-t]:pt-6", className)}
      {...props}
    />
  )
}

export {
  Card,
  CardHeader,
  CardFooter,
  CardTitle,
  CardAction,
  CardDescription,
  CardContent,
}
```

## `src/components/ui/input.jsx`

```jsx
import * as React from "react"
import { cn } from "cn"

function Input({
  className,
  type,
  ...props
}) {
  return (
    <input
      type={type}
      data-slot="input"
      className={cn(
        "h-9 w-full min-w-0 rounded-md border border-input bg-transparent px-3 py-1 text-base shadow-xs transition-[color,box-shadow] outline-none selection:bg-primary selection:text-primary-foreground file:inline-flex file:h-7 file:border-0 file:bg-transparent file:text-sm file:font-medium file:text-foreground placeholder:text-muted-foreground disabled:pointer-events-none disabled:cursor-not-allowed disabled:opacity-50 md:text-sm dark:bg-input/30",
        "focus-visible:border-ring focus-visible:ring-[3px] focus-visible:ring-ring/50",
        "aria-invalid:border-destructive aria-invalid:ring-destructive/20 dark:aria-invalid:ring-destructive/40",
        className
      )}
      {...props}
    />
  )
}

export { Input }
```

## `src/lib/availability.js`

```js
/** Simula o tempo de resposta de uma consulta ao catálogo. */
export function checkAvailability() {
  console.log('sincrono');
  Promise.resolve().then(() => console.log('microtask'));

  return new Promise((resolve) => {
    setTimeout(() => {
      console.log('macrotask');
      resolve();
    }, 650);
  });
}
```

## `src/lib/eventBus.js`

```js
const listeners = new Set();

/** Inscreve uma função e devolve o cancelamento da inscrição. */
export function subscribe(listener) {
  listeners.add(listener);
  return () => { listeners.delete(listener); };
}

/** Envia uma mensagem para quem está inscrito. */
export function emit(message) {
  listeners.forEach((listener) => listener(message));
}
```

## `src/lib/utils.js`

```js
export { cn } from "cn"
```
