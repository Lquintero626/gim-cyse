import React from "react";
import { Dumbbell, Flame, Target, Clock, CheckCircle2, ArrowRight, Zap, ShieldCheck, Trophy } from "lucide-react";
import { motion } from "framer-motion";

const routines = [
  {
    title: "Rutina de Pecho",
    subtitle: "Fuerza, volumen y definición",
    image: "https://images.unsplash.com/photo-1571019613914-85f342c6a11e?auto=format&fit=crop&w=1200&q=80",
    level: "Intermedio",
    time: "45-60 min",
    color: "from-red-500/90 to-zinc-950/95",
    exercises: [
      "Press banca plano — 4 x 12",
      "Press inclinado con mancuernas — 4 x 10",
      "Aperturas con mancuernas — 3 x 15",
      "Fondos para pecho — 3 x 12",
      "Flexiones — 3 series al fallo",
    ],
  },
  {
    title: "Rutina de Brazos",
    subtitle: "Bíceps, tríceps y fuerza superior",
    image: "https://images.unsplash.com/photo-1583454110551-21f2fa2afe61?auto=format&fit=crop&w=1200&q=80",
    level: "Principiante / Intermedio",
    time: "40-50 min",
    color: "from-amber-500/90 to-zinc-950/95",
    exercises: [
      "Curl con barra recta — 4 x 12",
      "Curl martillo — 3 x 12",
      "Curl alterno — 3 x 15",
      "Jalón de tríceps en polea — 4 x 12",
      "Extensión con mancuerna — 3 x 12",
    ],
  },
  {
    title: "Rutina de Piernas",
    subtitle: "Potencia, resistencia y crecimiento",
    image: "https://images.unsplash.com/photo-1434682881908-b43d0467b798?auto=format&fit=crop&w=1200&q=80",
    level: "Intermedio",
    time: "60 min",
    color: "from-emerald-500/90 to-zinc-950/95",
    exercises: [
      "Sentadilla libre — 4 x 12",
      "Prensa de piernas — 4 x 15",
      "Peso muerto rumano — 4 x 10",
      "Zancadas caminando — 3 x 20 pasos",
      "Pantorrillas — 4 x 20",
    ],
  },
];

const weeklyPlan = [
  ["Lunes", "Pecho + cardio suave"],
  ["Martes", "Piernas"],
  ["Miércoles", "Brazos + abdomen"],
  ["Jueves", "Descanso activo"],
  ["Viernes", "Pecho + brazos"],
  ["Sábado", "Piernas + cardio"],
  ["Domingo", "Descanso"],
];

function Logo() {
  return (
    <div className="flex items-center gap-3">
      <div className="relative grid h-12 w-12 place-items-center rounded-2xl bg-gradient-to-br from-red-500 to-amber-400 shadow-lg shadow-red-500/20">
        <Dumbbell className="h-7 w-7 text-white" />
        <span className="absolute -right-1 -top-1 h-3 w-3 rounded-full bg-white" />
      </div>
      <div>
        <h1 className="text-xl font-black tracking-wide text-white">GIM CYSE</h1>
        <p className="text-xs font-medium uppercase tracking-[0.3em] text-zinc-400">Disciplina que transforma</p>
      </div>
    </div>
  );
}

// Proyecto listo para subir a Vercel o Netlify
// Framework: React + TailwindCSS
// Nombre sugerido del proyecto: gim-cyse
//
// PASOS PARA SUBIR A VERCEL:
// 1. Crear cuenta en https://vercel.com
// 2. Subir este proyecto a GitHub
// 3. En Vercel seleccionar “Add New Project”
// 4. Importar el repositorio
// 5. Deploy automático
//
// PASOS PARA NETLIFY:
// 1. Crear cuenta en https://netlify.com
// 2. Arrastrar carpeta build/dist
// 3. Publicar sitio gratis
//
// Dominio sugerido:
// gim-cyse.vercel.app

export default function GimCyseLanding() {
  return (
    <main className="min-h-screen bg-zinc-950 text-white">
      <section className="relative overflow-hidden">
        <div className="absolute inset-0 bg-[radial-gradient(circle_at_top_left,rgba(239,68,68,0.28),transparent_35%),radial-gradient(circle_at_bottom_right,rgba(245,158,11,0.18),transparent_35%)]" />
        <div className="absolute inset-0 bg-[linear-gradient(rgba(255,255,255,0.04)_1px,transparent_1px),linear-gradient(90deg,rgba(255,255,255,0.04)_1px,transparent_1px)] bg-[size:60px_60px] opacity-30" />

        <nav className="relative mx-auto flex max-w-7xl items-center justify-between px-6 py-6">
          <Logo />
          <a href="#rutinas" className="hidden rounded-full bg-white px-5 py-3 text-sm font-bold text-zinc-950 transition hover:scale-105 md:inline-flex">Ver rutinas</a>
        </nav>

        <div className="relative mx-auto grid max-w-7xl items-center gap-12 px-6 pb-20 pt-10 md:grid-cols-2 md:pb-28 md:pt-20">
          <motion.div initial={{ opacity: 0, y: 24 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.7 }}>
            <span className="mb-5 inline-flex items-center gap-2 rounded-full border border-red-500/30 bg-red-500/10 px-4 py-2 text-sm font-semibold text-red-200">
              <Flame className="h-4 w-4" /> Catálogo oficial de rutinas
            </span>
            <h2 className="text-5xl font-black leading-tight tracking-tight md:text-7xl">
              Entrena con propósito. <span className="bg-gradient-to-r from-red-400 to-amber-300 bg-clip-text text-transparent">Transforma tu cuerpo.</span>
            </h2>
            <p className="mt-6 max-w-xl text-lg leading-8 text-zinc-300">
              En Gim CYSE preparamos rutinas efectivas para pecho, brazos y piernas, diseñadas para ganar fuerza, mejorar condición física y construir disciplina.
            </p>
            <div className="mt-8 flex flex-col gap-3 sm:flex-row">
              <a href="#rutinas" className="inline-flex items-center justify-center gap-2 rounded-full bg-gradient-to-r from-red-500 to-amber-400 px-7 py-4 font-black text-white shadow-xl shadow-red-500/20 transition hover:scale-105">
                Iniciar entrenamiento <ArrowRight className="h-5 w-5" />
              </a>
              <a href="#plan" className="inline-flex items-center justify-center rounded-full border border-white/15 px-7 py-4 font-bold text-white transition hover:bg-white/10">Ver plan semanal</a>
            </div>
          </motion.div>

          <motion.div initial={{ opacity: 0, scale: 0.94 }} animate={{ opacity: 1, scale: 1 }} transition={{ duration: 0.7, delay: 0.15 }} className="relative">
            <div className="absolute -inset-6 rounded-[2rem] bg-gradient-to-br from-red-500/20 to-amber-400/10 blur-3xl" />
            <div className="relative overflow-hidden rounded-[2rem] border border-white/10 bg-zinc-900 shadow-2xl">
              <img src="https://images.unsplash.com/photo-1534438327276-14e5300c3a48?auto=format&fit=crop&w=1400&q=80" alt="Entrenamiento profesional Gim CYSE" className="h-[520px] w-full object-cover opacity-80" />
              <div className="absolute inset-0 bg-gradient-to-t from-zinc-950 via-zinc-950/35 to-transparent" />
              <div className="absolute bottom-0 left-0 right-0 p-8">
                <div className="grid grid-cols-3 gap-3">
                  {["Fuerza", "Disciplina", "Resultados"].map((item) => (
                    <div key={item} className="rounded-2xl border border-white/10 bg-white/10 p-4 text-center backdrop-blur">
                      <p className="text-sm font-black">{item}</p>
                    </div>
                  ))}
                </div>
              </div>
            </div>
          </motion.div>
        </div>
      </section>

      <section className="mx-auto grid max-w-7xl gap-6 px-6 py-16 md:grid-cols-3">
        {[
          [Trophy, "Resultados reales", "Rutinas ordenadas para progresar semana a semana."],
          [ShieldCheck, "Técnica segura", "Ejercicios pensados para entrenar con control y disciplina."],
          [Zap, "Energía total", "Planificación para mejorar fuerza, resistencia y condición."],
        ].map(([Icon, title, text]) => (
          <div key={title} className="rounded-[2rem] border border-white/10 bg-zinc-900 p-8 shadow-xl">
            <Icon className="h-10 w-10 text-amber-300" />
            <h3 className="mt-5 text-2xl font-black">{title}</h3>
            <p className="mt-3 leading-7 text-zinc-400">{text}</p>
          </div>
        ))}
      </section>

      <section id="rutinas" className="mx-auto max-w-7xl px-6 py-20">
        <div className="mb-12 flex flex-col justify-between gap-6 md:flex-row md:items-end">
          <div>
            <p className="mb-3 text-sm font-black uppercase tracking-[0.3em] text-red-400">Rutinas Gim CYSE</p>
            <h2 className="text-4xl font-black md:text-5xl">Catálogo de entrenamiento</h2>
          </div>
          <p className="max-w-xl text-zinc-400">Cada rutina incluye ejercicios base, repeticiones y enfoque muscular para entrenar con orden y mejores resultados.</p>
        </div>

        <div className="grid gap-8 lg:grid-cols-3">
          {routines.map((routine, index) => (
            <motion.article key={routine.title} initial={{ opacity: 0, y: 28 }} whileInView={{ opacity: 1, y: 0 }} viewport={{ once: true }} transition={{ duration: 0.55, delay: index * 0.1 }} className="group overflow-hidden rounded-[2rem] border border-white/10 bg-zinc-900 shadow-2xl shadow-black/30">
              <div className="relative h-72 overflow-hidden">
                <img src={routine.image} alt={routine.title} className="h-full w-full object-cover transition duration-700 group-hover:scale-110" />
                <div className={`absolute inset-0 bg-gradient-to-t ${routine.color}`} />
                <div className="absolute bottom-0 p-6">
                  <h3 className="text-3xl font-black">{routine.title}</h3>
                  <p className="mt-2 text-zinc-200">{routine.subtitle}</p>
                </div>
              </div>
              <div className="p-6">
                <div className="mb-5 flex flex-wrap gap-3">
                  <span className="inline-flex items-center gap-2 rounded-full bg-white/10 px-3 py-2 text-xs font-bold text-zinc-200"><Target className="h-4 w-4" /> {routine.level}</span>
                  <span className="inline-flex items-center gap-2 rounded-full bg-white/10 px-3 py-2 text-xs font-bold text-zinc-200"><Clock className="h-4 w-4" /> {routine.time}</span>
                </div>
                <ul className="space-y-3">
                  {routine.exercises.map((exercise) => (
                    <li key={exercise} className="flex gap-3 text-sm leading-6 text-zinc-300">
                      <CheckCircle2 className="mt-0.5 h-5 w-5 shrink-0 text-emerald-400" />
                      <span>{exercise}</span>
                    </li>
                  ))}
                </ul>
              </div>
            </motion.article>
          ))}
        </div>
      </section>

      <section id="plan" className="bg-zinc-900/70 py-20">
        <div className="mx-auto grid max-w-7xl gap-10 px-6 lg:grid-cols-[0.8fr_1.2fr] lg:items-center">
          <div>
            <span className="mb-5 inline-flex items-center gap-2 rounded-full bg-amber-400/10 px-4 py-2 text-sm font-bold text-amber-300"><Zap className="h-4 w-4" /> Organización semanal</span>
            <h2 className="text-4xl font-black md:text-5xl">Plan recomendado para iniciar</h2>
            <p className="mt-5 text-zinc-400">Una estructura sencilla para trabajar el cuerpo con equilibrio, descanso y constancia.</p>
          </div>
          <div className="overflow-hidden rounded-[2rem] border border-white/10 bg-zinc-950 shadow-2xl">
            {weeklyPlan.map(([day, work]) => (
              <div key={day} className="grid grid-cols-[110px_1fr] border-b border-white/10 last:border-b-0">
                <div className="bg-white/5 p-5 font-black text-red-300">{day}</div>
                <div className="p-5 text-zinc-200">{work}</div>
              </div>
            ))}
          </div>
        </div>
      </section>

      <section className="mx-auto max-w-7xl px-6 py-20">
        <div className="grid gap-10 lg:grid-cols-2 lg:items-center">
          <div className="overflow-hidden rounded-[2.5rem] border border-white/10 shadow-2xl">
            <img src="https://images.unsplash.com/photo-1605296867304-46d5465a13f1?auto=format&fit=crop&w=1300&q=80" alt="Entrenamiento Gim CYSE" className="h-[520px] w-full object-cover" />
          </div>
          <div>
            <p className="mb-3 text-sm font-black uppercase tracking-[0.3em] text-red-400">Recomendaciones</p>
            <h2 className="text-4xl font-black md:text-5xl">Antes de iniciar tu rutina</h2>
            <div className="mt-8 space-y-4">
              {[
                "Hidrátate antes, durante y después del entrenamiento.",
                "Descansa de 60 a 90 segundos entre series normales.",
                "En ejercicios pesados, descansa hasta 2 minutos.",
                "No entrenes el mismo músculo fuerte todos los días.",
                "Combina entrenamiento con buena alimentación y descanso.",
              ].map((item) => (
                <div key={item} className="flex gap-3 rounded-2xl bg-white/5 p-4">
                  <CheckCircle2 className="h-6 w-6 shrink-0 text-emerald-400" />
                  <p className="text-zinc-300">{item}</p>
                </div>
              ))}
            </div>
          </div>
        </div>
      </section>

      <section className="mx-auto max-w-7xl px-6 py-20">
        <div className="overflow-hidden rounded-[2.5rem] border border-white/10 bg-gradient-to-br from-red-600 via-zinc-900 to-amber-500 p-10 shadow-2xl md:p-14">
          <div className="grid gap-10 md:grid-cols-2 md:items-center">
            <div>
              <h2 className="text-4xl font-black md:text-5xl">Tu cambio comienza con una decisión.</h2>
              <p className="mt-5 text-lg text-zinc-100">Entrena con disciplina, respeta el proceso y convierte cada repetición en progreso.</p>
            </div>
            <div className="rounded-[2rem] bg-white/10 p-8 backdrop-blur">
              <p className="text-2xl font-black">GIM CYSE</p>
              <p className="mt-2 text-zinc-100">Disciplina que transforma.</p>
              <p className="mt-6 text-sm text-zinc-200">Rutinas profesionales para pecho, brazos y piernas.</p>
            </div>
          </div>
        </div>
      </section>

            <section className="mx-auto max-w-7xl px-6 py-20">
        <div className="mb-10 text-center">
          <p className="mb-3 text-sm font-black uppercase tracking-[0.3em] text-amber-300">Membresías Gim CYSE</p>
          <h2 className="text-4xl font-black md:text-5xl">Planes y precios</h2>
        </div>

        <div className="grid gap-6 md:grid-cols-3">
          {[
            ["Básico", "$15", ["Acceso general", "Rutinas básicas", "Área cardio"]],
            ["PRO", "$25", ["Rutinas premium", "Seguimiento", "Área pesas + cardio"]],
            ["Elite", "$40", ["Entrenamiento completo", "Asesoría personalizada", "Rutinas PDF descargables"]],
          ].map(([name, price, benefits]) => (
            <div key={name} className="rounded-[2rem] border border-white/10 bg-zinc-900 p-8 shadow-2xl">
              <h3 className="text-3xl font-black">{name}</h3>
              <p className="mt-4 text-5xl font-black text-red-400">{price}</p>
              <div className="mt-6 space-y-3">
                {benefits.map((item) => (
                  <div key={item} className="flex items-center gap-3">
                    <CheckCircle2 className="h-5 w-5 text-emerald-400" />
                    <span className="text-zinc-300">{item}</span>
                  </div>
                ))}
              </div>
            </div>
          ))}
        </div>
      </section>

      <section className="bg-zinc-900 py-20">
        <div className="mx-auto max-w-7xl px-6">
          <div className="mb-12 text-center">
            <p className="mb-3 text-sm font-black uppercase tracking-[0.3em] text-red-400">Suplementos</p>
            <h2 className="text-4xl font-black md:text-5xl">Zona fitness y nutrición</h2>
          </div>

          <div className="grid gap-6 md:grid-cols-3">
            {[
              ["Proteína Whey", "https://images.unsplash.com/photo-1517836357463-d25dfeac3438?auto=format&fit=crop&w=900&q=80"],
              ["Pre Entreno", "https://images.unsplash.com/photo-1518611012118-696072aa579a?auto=format&fit=crop&w=900&q=80"],
              ["Vitaminas Fitness", "https://images.unsplash.com/photo-1571019614242-c5c5dee9f50b?auto=format&fit=crop&w=900&q=80"],
            ].map(([title, image]) => (
              <div key={title} className="overflow-hidden rounded-[2rem] border border-white/10 bg-zinc-950">
                <img src={image} alt={title} className="h-72 w-full object-cover" />
                <div className="p-6">
                  <h3 className="text-2xl font-black">{title}</h3>
                  <button className="mt-5 rounded-full bg-gradient-to-r from-red-500 to-amber-400 px-5 py-3 font-black text-white">
                    Comprar
                  </button>
                </div>
              </div>
            ))}
          </div>
        </div>
      </section>

      <section className="mx-auto max-w-7xl px-6 py-20">
        <div className="grid gap-8 md:grid-cols-2">
          <div className="rounded-[2rem] border border-white/10 bg-zinc-900 p-8">
            <h2 className="text-3xl font-black">Sistema de Clientes</h2>
            <p className="mt-4 leading-7 text-zinc-400">Control de usuarios, membresías, pagos y progreso físico.</p>
            <div className="mt-6 space-y-3">
              {[
                "Registro de clientes",
                "Control de pagos",
                "Historial de entrenamiento",
                "Seguimiento de progreso",
              ].map((item) => (
                <div key={item} className="flex items-center gap-3 rounded-xl bg-white/5 p-4">
                  <CheckCircle2 className="h-5 w-5 text-emerald-400" />
                  <span>{item}</span>
                </div>
              ))}
            </div>
          </div>

          <div className="rounded-[2rem] border border-white/10 bg-gradient-to-br from-red-600 to-amber-500 p-8 shadow-2xl">
            <h2 className="text-3xl font-black text-white">App móvil Gim CYSE</h2>
            <p className="mt-4 leading-7 text-zinc-100">Diseño responsive tipo aplicación fitness para celulares Android y iPhone.</p>
            <div className="mt-8 rounded-[2rem] bg-black/30 p-6 backdrop-blur">
              <p className="text-xl font-black">Funciones:</p>
              <ul className="mt-4 space-y-3 text-zinc-100">
                <li>• Rutinas personalizadas</li>
                <li>• Seguimiento corporal</li>
                <li>• Calendario fitness</li>
                <li>• Descarga de PDFs</li>
                <li>• Contacto por WhatsApp</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <a href="https://wa.me/50500000000" className="fixed bottom-6 right-6 z-50 rounded-full bg-green-500 p-5 shadow-2xl transition hover:scale-110">
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32" fill="white" className="h-8 w-8">
          <path d="M16 .4C7.4.4.5 7.3.5 15.8c0 3 1 5.9 2.9 8.2L.4 31.6l7.8-2.8c2.2 1.2 4.7 1.9 7.3 1.9 8.6 0 15.5-6.9 15.5-15.5S24.6.4 16 .4z"/>
        </svg>
      </a>

      <footer className="border-t border-white/10 bg-black px-6 py-10">
        <div className="mx-auto flex max-w-7xl flex-col justify-between gap-6 md:flex-row md:items-center">
          <Logo />
          <div className="text-sm text-zinc-400 md:text-right">
            <p>Catálogo profesional de rutinas</p>
            <p className="mt-1">Pecho • Brazos • Piernas</p>
          </div>
        </div>
      </footer>
    </main>
  );
}
