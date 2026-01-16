<script setup lang="ts">
import { Github, Linkedin, Mail, MessageCircle, Briefcase, Code2, Award, ExternalLink } from "lucide-vue-next";

const skills = [
  { name: "React", level: 95 },
  { name: "TypeScript", level: 92 },
  { name: "Redux / RTK Query", level: 90 },
  { name: "Node.js", level: 85 },
  { name: "PostgreSQL", level: 75 },
  { name: "Docker / Kubernetes", level: 72 },
  { name: "WebSocket", level: 70 },
  { name: "CI/CD", level: 68 },
];

const projects = [
  {
    title: "Formulex",
    description: "Custom formula language with parser and AST (like Excel)",
    tech: ["TypeScript", "AST", "Parser"],
    icon: "🧮",
  },
  {
    title: "BPMN Engine",
    description: "Business process automation engine",
    tech: ["Node.js", "Redis", "Kubernetes"],
    icon: "⚙️",
  },
  {
    title: "LLM Platform",
    description: "AI-integrated platform for Kazan Digital Week",
    tech: ["React", "RTK Query", "Chakra UI"],
    icon: "🤖",
  },
];

const experience = [
  {
    company: "Контур (Bipium)",
    role: "Frontend Developer (React, TypeScript)",
    period: "March 2023 — Present",
    current: true,
  },
  {
    company: "TATTELECOM",
    role: "Frontend Developer (React, Next.js)",
    period: "January 2021 — March 2023",
    current: false,
  },
];
</script>

<template>
  <div class="min-h-screen bg-gradient-to-br from-slate-950 via-blue-950 to-indigo-950 relative overflow-hidden">
    <div
      class="absolute inset-0 bg-[radial-gradient(ellipse_at_top,_var(--tw-gradient-stops))] from-blue-900/20 via-transparent to-transparent"
    ></div>
    <div
      class="absolute inset-0 bg-[radial-gradient(ellipse_at_bottom_right,_var(--tw-gradient-stops))] from-indigo-900/20 via-transparent to-transparent"
    ></div>

    <div class="absolute inset-0 opacity-50">
      <div class="absolute top-[10%] left-[20%] w-1 h-1 bg-blue-200 rounded-full animate-pulse"></div>
      <div
        class="absolute top-[30%] left-[60%] w-1 h-1 bg-indigo-200 rounded-full animate-pulse"
        style="animation-delay: 0.5s"
      ></div>
      <div
        class="absolute top-[50%] left-[80%] w-0.5 h-0.5 bg-blue-300 rounded-full animate-pulse"
        style="animation-delay: 1s"
      ></div>
      <div
        class="absolute top-[70%] left-[30%] w-1 h-1 bg-indigo-300 rounded-full animate-pulse"
        style="animation-delay: 1.5s"
      ></div>
      <div
        class="absolute top-[20%] left-[90%] w-0.5 h-0.5 bg-blue-200 rounded-full animate-pulse"
        style="animation-delay: 2s"
      ></div>
    </div>

    <div class="container mx-auto px-4 py-16 relative z-10">
      <div class="max-w-4xl mx-auto">
        <div class="text-center mb-12">
          <div
            class="inline-block p-1 bg-gradient-to-r from-blue-500 via-indigo-500 to-blue-600 rounded-full mb-6 shadow-lg shadow-blue-500/50"
          >
            <div class="bg-slate-950 rounded-full px-6 py-2">
              <p class="text-blue-300 text-sm font-medium">✨ Open to opportunities</p>
            </div>
          </div>

          <h1
            class="text-5xl md:text-6xl font-bold text-white mb-4 bg-clip-text text-transparent bg-gradient-to-r from-blue-200 via-indigo-200 to-blue-300"
          >
            Alexander Mikheev
          </h1>

          <p class="text-xl text-blue-100 mb-2">Frontend Developer (React, TypeScript)</p>

          <p class="text-blue-300/80 max-w-2xl mx-auto mb-8">
            Frontend developer specializing in highload systems, complex business logic and real-time interfaces.
            5+ years building enterprise B2B products, low-code platforms and AI tools.
          </p>

          <div class="flex justify-center gap-4 flex-wrap">
            <a
              href="https://github.com/SatoruFF"
              target="_blank"
              class="flex items-center gap-2 px-4 py-2 bg-slate-900/50 hover:bg-slate-800/70 backdrop-blur-sm border border-blue-500/30 hover:border-blue-400/50 text-white rounded-lg transition-all shadow-lg shadow-blue-900/20"
            >
              <Github :size="20" />
              <span>GitHub</span>
            </a>

            <a
              href="https://t.me/luvvrOne"
              target="_blank"
              class="flex items-center gap-2 px-4 py-2 bg-blue-600/80 hover:bg-blue-600 backdrop-blur-sm text-white rounded-lg transition-all shadow-lg shadow-blue-600/30"
            >
              <MessageCircle :size="20" />
              <span>Telegram</span>
            </a>

            <a
              href="mailto:luvvrOne@outlook.com"
              class="flex items-center gap-2 px-4 py-2 bg-indigo-600/80 hover:bg-indigo-600 backdrop-blur-sm text-white rounded-lg transition-all shadow-lg shadow-indigo-600/30"
            >
              <Mail :size="20" />
              <span>Email</span>
            </a>
          </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-16">
          <div
            class="bg-slate-900/30 backdrop-blur-md rounded-xl p-6 border border-blue-500/20 shadow-xl shadow-blue-900/20"
          >
            <div class="text-blue-400 text-3xl font-bold mb-2">5+</div>
            <div class="text-blue-200">years of experience</div>
          </div>

          <div
            class="bg-slate-900/30 backdrop-blur-md rounded-xl p-6 border border-indigo-500/20 shadow-xl shadow-indigo-900/20"
          >
            <div class="text-indigo-400 text-3xl font-bold mb-2">15+</div>
            <div class="text-blue-200">projects delivered</div>
          </div>

          <div
            class="bg-slate-900/30 backdrop-blur-md rounded-xl p-6 border border-blue-500/20 shadow-xl shadow-blue-900/20"
          >
            <div class="text-cyan-400 text-3xl font-bold mb-2">React/Node</div>
            <div class="text-blue-200">primary stack</div>
          </div>
        </div>

        <div
          class="bg-slate-900/30 backdrop-blur-md rounded-2xl p-8 border border-blue-500/20 shadow-2xl shadow-blue-900/20 mb-8"
        >
          <div class="flex items-center gap-3 mb-6">
            <Code2 :size="28" class="text-blue-400" />
            <h2 class="text-2xl font-bold text-white">Tech Stack</h2>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div v-for="{ name, level } in skills" :key="name">
              <div class="flex justify-between mb-2">
                <span class="text-blue-100 font-medium">{{ name }}</span>
                <span class="text-blue-400/60 text-sm">{{ level }}%</span>
              </div>
              <div class="h-2 bg-slate-800/50 rounded-full overflow-hidden border border-blue-900/30">
                <div
                  class="h-full bg-gradient-to-r from-blue-500 via-indigo-500 to-blue-600 rounded-full transition-all duration-1000 shadow-lg shadow-blue-500/50"
                  :style="{ width: `${level}%` }"
                />
              </div>
            </div>
          </div>
        </div>

        <div
          class="bg-slate-900/30 backdrop-blur-md rounded-2xl p-8 border border-blue-500/20 shadow-2xl shadow-blue-900/20 mb-8"
        >
          <div class="flex items-center gap-3 mb-6">
            <Award :size="28" class="text-indigo-400" />
            <h2 class="text-2xl font-bold text-white">Featured Projects</h2>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
            <div
              v-for="{ title, description, tech, icon } in projects"
              :key="title"
              class="bg-slate-950/50 backdrop-blur-sm rounded-xl p-6 border border-blue-500/20 hover:border-indigo-400/50 transition-all shadow-lg shadow-blue-900/10 hover:shadow-indigo-500/20"
            >
              <div class="text-4xl mb-4">{{ icon }}</div>
              <h3 class="text-xl font-bold text-white mb-2">{{ title }}</h3>
              <p class="text-blue-300/70 text-sm mb-4">{{ description }}</p>
              <div class="flex flex-wrap gap-2">
                <span
                  v-for="item in tech"
                  :key="item"
                  class="px-2 py-1 bg-blue-900/30 border border-blue-500/30 text-blue-300 text-xs rounded-md"
                >
                  {{ item }}
                </span>
              </div>
            </div>
          </div>
        </div>

        <div
          class="bg-slate-900/30 backdrop-blur-md rounded-2xl p-8 border border-blue-500/20 shadow-2xl shadow-blue-900/20"
        >
          <div class="flex items-center gap-3 mb-6">
            <Briefcase :size="28" class="text-cyan-400" />
            <h2 class="text-2xl font-bold text-white">Work Experience</h2>
          </div>

          <div class="space-y-6">
            <div v-for="({ company, role, period, current }, index) in experience" :key="index" class="flex gap-4">
              <div class="flex flex-col items-center">
                <div
                  class="w-3 h-3 rounded-full shadow-lg"
                  :class="current ? 'bg-cyan-400 shadow-cyan-400/50' : 'bg-blue-700 shadow-blue-700/30'"
                />
                <div v-if="index < experience.length - 1" class="w-0.5 h-full bg-blue-800/50 mt-2" />
              </div>

              <div class="flex-1 pb-8">
                <div class="flex items-start justify-between mb-2">
                  <div>
                    <h3 class="text-xl font-bold text-white">{{ role }}</h3>
                    <p class="text-indigo-400">{{ company }}</p>
                  </div>
                  <span
                    v-if="current"
                    class="px-3 py-1 bg-cyan-900/30 border border-cyan-500/30 text-cyan-400 text-xs rounded-full"
                  >
                    Current
                  </span>
                </div>
                <p class="text-blue-300/60 text-sm">{{ period }}</p>
              </div>
            </div>
          </div>
        </div>

        <!-- CTA -->
        <div class="text-center mt-12">
          <p class="text-blue-300/80 mb-6">Let's discuss interesting projects</p>
          <a
            href="https://t.me/luvvrOne"
            target="_blank"
            class="inline-flex items-center gap-2 px-8 py-4 bg-gradient-to-r from-blue-600 via-indigo-600 to-blue-700 hover:from-blue-700 hover:via-indigo-700 hover:to-blue-800 text-white font-semibold rounded-xl transition-all transform hover:scale-105 shadow-xl shadow-blue-600/30"
          >
            <MessageCircle :size="20" />
            <span>Contact on Telegram</span>
            <ExternalLink :size="16" />
          </a>
        </div>
      </div>
    </div>

    <footer class="border-t border-blue-900/30 py-8 relative z-10 backdrop-blur-sm">
      <div class="container mx-auto px-4 text-center text-blue-400/60 text-sm">
        <p>© 2026 Alexander Mikheev • Moscow, Russia</p>
        <p class="mt-2">Built with Vue 3, TypeScript and Tailwind CSS</p>
      </div>
    </footer>
  </div>
</template>
