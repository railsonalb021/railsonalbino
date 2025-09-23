<script setup lang="ts">
import { Icon } from '@iconify/vue'

const nome = ref("")
const email = ref("")
const mensagem = ref("")

const enviarWhatsApp = () => {
  const telefone = "5521999406429"
  const texto = `Olá, meu nome é ${nome.value}%0AEmail: ${email.value}%0AMensagem: ${mensagem.value}`
  const url = `https://wa.me/${telefone}?text=${texto}`

  window.open(url, "_blank")
}

const openAccordion = ref<number | null>(null)

const toggleAccordion = (index: number) => {
  openAccordion.value = openAccordion.value === index ? null : index
}

const accordions = [
  {
    title: "Experiência Profissional",
    content:
      "Atuo como estagiário na parte de frontend criando interfaces modernas e responsivas com Vue, Nuxt, Tailwind e TypeScript.",
  },
  {
    title: "Formação Acadêmica",
    content:
      "Graduando em Ciência da Computação na universidade Estácio de Sá, sempre em busca de aprimorar minhas habilidades em desenvolvimento e design.",
  },
  {
    title: "Objetivos",
    content:
      "Meu objetivo é transformar ideias em soluções digitais inovadoras, com foco em performance, acessibilidade e experiência do usuário.",
  },
]
</script>

<template>
  <div class="min-h-screen">
    <section id="início" class="flex flex-col items-center justify-center min-h-screen text-center px-6">
      <h1 class="text-5xl md:text-7xl font-extralight text-white tracking-tight">
        Bem-vindo ao meu <span class="font-extralight text-gray-600">portfólio</span>
      </h1>
      <p class="mt-6 text-lg md:text-xl text-gray-400 font-extralight max-w-2xl leading-relaxed">
        Explore meus projetos e habilidades desenvolvidos com paixão, foco no design minimalista
        e experiências funcionais.
      </p>
      <a
        href="#projetos"
        class="mt-12 px-10 py-3 rounded-full text-white font-extralight border border-gray-700 bg-gray-900/40 hover:bg-blue-500 hover:border-blue-500 hover:text-white transition-all duration-300 shadow-lg"
      >
        Ver Projetos
      </a>
    </section>

    <section id="sobre-mim" class="px-6 md:px-60 mb-10">
  <div class="bg-gray-900/0 rounded-3xl shadow-2xl p-10 md:p-16 flex flex-col md:flex-row items-center gap-12 md:gap-20">
    
    <div class="relative">
      <div class="rounded-full"></div>
      <img
        src="/profile2.jpg"
        alt="Foto de Railson Albino"
        class="relative w-56 h-56 rounded-full shadow-2xl object-cover transform hover:scale-105 transition-transform duration-500"
      />
    </div>

    <div class="text-gray-300 max-w-xl text-justify md:text-left">
      <h2 class="text-4xl md:text-5xl font-extralight text-white mb-6 text-center md:text-left">Sobre Mim</h2>
      <p class="leading-relaxed text-lg md:text-xl">
        Olá! Meu nome é <span class="text-blue-400 font-medium">Railson Albino</span>, desenvolvedor frontend apaixonado por criar soluções
        <span class="text-gray-200 font-medium"> inovadoras, minimalistas e eficientes</span>.  
        Estou sempre aprendendo e evoluindo profissionalmente, buscando transformar ideias em experiências digitais únicas.
      </p>
      <p class="mt-4 leading-relaxed text-gray-400">
        Este portfólio reúne meus principais trabalhos e projetos — sinta-se à vontade para explorar e se conectar comigo!
      </p>
      <a 
        href="#contato"
        class="inline-block mt-6 px-8 py-3 rounded-full bg-blue-500 hover:bg-blue-600 text-white font-medium transition-colors duration-300 shadow-lg"
      >
        Entrar em Contato
      </a>
    </div>
  </div>
</section>

<section
    id="mais_sobre_mim"
    class="py-32 px-6 md:px-20 bg-gray-900/0 rounded-3xl mx-auto max-w-4xl"
  >
    <h2
      class="text-4xl md:text-5xl font-extralight text-center text-white mb-16"
    >
      Mais Sobre Mim
    </h2>

    <div class="space-y-6">
      <div
        v-for="(item, index) in accordions"
        :key="index"
        class="bg-gray-800/50 rounded-2xl shadow-lg overflow-hidden transition-all"
      >
        <button
          class="w-full flex justify-between items-center p-6 text-left text-white font-medium hover:text-blue-400 transition-colors duration-300"
          @click="toggleAccordion(index)"
        >
          <span>{{ item.title }}</span>
          <svg
            :class="[
              'w-5 h-5 transform transition-transform duration-300',
              openAccordion === index ? 'rotate-180 text-blue-400' : 'rotate-0',
            ]"
            fill="none"
            stroke="currentColor"
            viewBox="0 0 24 24"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M19 9l-7 7-7-7"
            />
          </svg>
        </button>

        <div
          v-show="openAccordion === index"
          class="px-6 pb-6 text-gray-300 leading-relaxed animate-fadeIn"
        >
          {{ item.content }}
        </div>
      </div>
    </div>
  </section>

    <section id="habilidades" class="py-32 px-6 md:px-20 bg-gray-900/0 rounded-3xl mx-auto max-w-6xl">
  <h2 class="text-4xl md:text-5xl font-extralight text-center text-white mb-16">Habilidades</h2>
  <div class="grid gap-10 md:grid-cols-2 lg:grid-cols-4">

    <div class="flex flex-col items-center p-6 bg-gray-800/50 rounded-xl shadow-xl hover:scale-105 transition-transform duration-300">
      <Icon icon="devicon:nuxt" class="w-16 h-16 mb-4" />
      <span class="text-white font-medium">Nuxt.js</span>
    </div>

    <div class="flex flex-col items-center p-6 bg-gray-800/50 rounded-xl shadow-xl hover:scale-105 transition-transform duration-300">
      <Icon icon="devicon:vuejs" class="w-16 h-16 mb-4" />
      <span class="text-white font-medium">Vue.js</span>
    </div>

    <div class="flex flex-col items-center p-6 bg-gray-800/50 rounded-xl shadow-xl hover:scale-105 transition-transform duration-300">
      <Icon icon="devicon:typescript" class="w-16 h-16 mb-4" />
      <span class="text-white font-medium">TypeScript</span>
    </div>

    <div class="flex flex-col items-center p-6 bg-gray-800/50 rounded-xl shadow-xl hover:scale-105 transition-transform duration-300">
      <Icon icon="devicon:tailwindcss" class="w-16 h-16 mb-4" />
      <span class="text-white font-medium">Tailwind CSS</span>
    </div>

    <div class="flex flex-col items-center p-6 bg-gray-800/50 rounded-xl shadow-xl hover:scale-105 transition-transform duration-300">
      <Icon icon="devicon:html5" class="w-16 h-16 mb-4" />
      <span class="text-white font-medium">HTML5</span>
    </div>

    <div class="flex flex-col items-center p-6 bg-gray-800/50 rounded-xl shadow-xl hover:scale-105 transition-transform duration-300">
      <Icon icon="devicon:css3" class="w-16 h-16 mb-4" />
      <span class="text-white font-medium">CSS3</span>
    </div>

    <div class="flex flex-col items-center p-6 bg-gray-800/50 rounded-xl shadow-xl hover:scale-105 transition-transform duration-300">
      <Icon icon="devicon:javascript" class="w-16 h-16 mb-4" />
      <span class="text-white font-medium">JavaScript</span>
    </div>

    <div class="flex flex-col items-center p-6 bg-gray-800/50 rounded-xl shadow-xl hover:scale-105 transition-transform duration-300">
      <Icon icon="devicon:eslint" class="w-16 h-16 mb-4" />
      <span class="text-white font-medium">Eslint</span>
    </div>
  </div>
</section>

    <section id="projetos" class="py-32 px-6 md:px-0 bg-gray-900/0 rounded-3xl mx-auto max-w-6xl">
  <h2 class="text-4xl md:text-5xl font-extralight text-center text-white mb-16">Projetos</h2>
  <div class="grid gap-20 md:grid-cols-2 lg:grid-cols-3">
    <div 
      class="flex flex-col p-6 w-96 bg-gray-800/50 rounded-2xl shadow-lg hover:scale-105 transition-transform duration-300"
    >
      <h3 class="text-2xl font-light text-white mb-3 hover:text-blue-400 transition-colors duration-300">NayTeacher</h3>
      <p class="text-gray-300 mb-6">Portfólio de uma professora de inglês.</p>
      <div class="mt-auto flex gap-4">
        <NuxtLink
          to="https://github.com/railsonalb021/teachernay"
          target="_blank"
          class="flex-1 text-center text-sm px-6 py-2 text-white rounded-full border border-gray-700 hover:bg-blue-500 hover:border-blue-500 transition-all"
        >
          GitHub
        </NuxtLink>
        <NuxtLink
          to="https://teachernay.vercel.app/"
          target="_blank"
          class="flex-1 text-center text-sm px-6 py-2 text-white rounded-full border border-gray-700 hover:bg-blue-500 hover:border-blue-500 transition-all"
        >
          Site
        </NuxtLink>
      </div>
    </div>

    <div 
      class="flex flex-col p-6 w-96 bg-gray-800/50 rounded-2xl shadow-lg hover:scale-105 transition-transform duration-300"
    >
      <h3 class="text-2xl font-light text-white mb-3 hover:text-blue-400 transition-colors duration-300">RaiReact</h3>
      <p class="text-gray-300 mb-6">Mini portfólio pessoal desenvolvido em React.</p>
      <div class="mt-auto flex gap-4">
        <NuxtLink
          to="https://github.com/railsonalb021/raireact"
          target="_blank"
          class="flex-1 text-center text-sm px-6 py-2 text-white rounded-full border border-gray-700 hover:bg-blue-500 hover:border-blue-500 transition-all"
        >
          GitHub
        </NuxtLink>
        <NuxtLink
          to="https://raireact.vercel.app/"
          target="_blank"
          class="flex-1 text-center text-sm px-6 py-2 text-white rounded-full border border-gray-700 hover:bg-blue-500 hover:border-blue-500 transition-all"
        >
          Site
        </NuxtLink>
      </div>
    </div>

    <div 
      class="flex flex-col p-6 w-96 bg-gray-800/50 rounded-2xl shadow-lg hover:scale-105 transition-transform duration-300"
    >
      <h3 class="text-2xl font-light text-white mb-3 hover:text-blue-400 transition-colors duration-300">RaiReact</h3>
      <p class="text-gray-300 mb-6">Mini portfólio desenvolvido em React.</p>
      <div class="mt-auto flex gap-4">
        <NuxtLink
          to="https://teachernay.vercel.app/"
          target="_blank"
          class="flex-1 text-center text-sm px-6 py-2 text-white rounded-full border border-gray-700 hover:bg-blue-500 hover:border-blue-500 transition-all"
        >
          GitHub
        </NuxtLink>
        <NuxtLink
          to="https://teachernay.vercel.app/"
          target="_blank"
          class="flex-1 text-center text-sm px-6 py-2 text-white rounded-full border border-gray-700 hover:bg-blue-500 hover:border-blue-500 transition-all"
        >
          Site
        </NuxtLink>
      </div>
    </div>
  </div>
</section>


    <section id="depoimentos" class="py-32 px-6 md:px-20 bg-gray-900/0 rounded-3xl mx-auto max-w-6xl">
      <h2 class="text-4xl md:text-5xl font-extralight text-center text-white mb-16">Depoimentos</h2>
      <div class="grid md:grid-cols-2 gap-10">
        <div class="p-6 bg-gray-800/50 rounded-xl shadow-lg hover:scale-105 transition-transform duration-300">
          <p class="text-gray-200 italic">"Railson é um desenvolvedor extremamente talentoso, comprometido e detalhista. Seus projetos são sempre elegantes e funcionais."</p>
          <h4 class="text-blue-400 mt-4 font-medium">— Nayara Bonini, Cliente</h4>
        </div>
        <div class="p-6 bg-gray-800/50 rounded-xl shadow-lg hover:scale-105 transition-transform duration-300">
          <p class="text-gray-200 italic">"Trabalhar com Railson foi incrível! Ele consegue transformar ideias em soluções minimalistas e modernas."</p>
          <h4 class="text-blue-400 mt-4 font-medium">— Victor Mendes, Colega de Trabalho</h4>
        </div>
      </div>
    </section>

    <section id="contato" class="py-6 bg-gray-900/0 border border-gray-800 max-w-md h-[30rem] mx-auto rounded-3xl flex flex-col items-center justify-center">
    <h2 class="text-4xl md:text-5xl font-extralight text-center text-white mt-14">Contato</h2>
    <div class="flex flex-col items-center gap-6 w-full mt-6">
      <Input id="nome" v-model="nome" label="Nome:" placeholder="Nome" class="w-full max-w-md ml-28" />
      <Input id="email" v-model="email" label="Email:" placeholder="Seu email" class="w-full max-w-md ml-28" />
      <Input id="mensagem" v-model="mensagem" label="Mensagem:" placeholder="Mensagem" class="w-full max-w-md ml-28" />
      <button
        class="px-12 py-3 mb-12 rounded-full bg-blue-500 text-white font-medium hover:bg-blue-600 transition-colors duration-300 shadow-lg" @click="enviarWhatsApp"
      >
        Enviar
      </button>
    </div>
  </section>
</div>
</template>

<style scoped>
@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(-5px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
.animate-fadeIn {
  animation: fadeIn 0.3s ease-in-out;
}
</style>
