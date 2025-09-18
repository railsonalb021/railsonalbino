<script setup lang="ts"></script>

<template>
    <div class="flex flex-col items-center justify-center pt-36">
        <h1 class="text-4xl italic font-extralight text-gray-900 ">Bem-vindo ao meu portfólio!</h1>
        <h2 class="text-2xl italic font-extralight text-gray-700 mt-4">Explore meus projetos e habilidades.</h2>
    </div>

    <section id="sobre mim">
        <div class="flex justify-center items-center mt-32">
            <h2 class="text-3xl italic font-extralight text-gray-900">Sobre Mim</h2>
        </div>
        <div class="flex items-center justify-center mt-20 px-8">
            <img src="/profile.png" alt="Foto de Railson Albino" class="w-60 h-64 rounded-full border-4 border-gray-300 shadow-lg mr-8" />
            <p class="text-lg italic font-extralight text-gray-600 max-w-3xl text-center">
                Olá! Meu nome é Railson Albino e sou um desenvolvedor apaixonado por criar soluções inovadoras e eficientes. Com experiência em diversas tecnologias, estou sempre buscando aprender e crescer profissionalmente. Este portfólio é uma coleção dos meus melhores trabalhos e projetos. Sinta-se à vontade para explorar e entrar em contato!
            </p>
        </div>
    </section>

    <section id="projetos">
        <h2 class="text-3xl italic font-extralight text-gray-900 text-center mt-20">Meus Projetos</h2>
        <div class="flex flex-col items-center justify-center mt-20 space-y-8 mb-40">
            <div class="w-3/4 p-6 border border-gray-300 rounded-lg shadow-lg hover:shadow-xl transition-shadow duration-300">
                <h3 class="text-xl italic font-extralight text-gray-800 mb-2">Projeto 1</h3>
                <p class="text-gray-600">Descrição breve do Projeto 1.</p>
            </div>
            <div class="w-3/4 p-6 border border-gray-300 rounded-lg shadow-lg hover:shadow-xl transition-shadow duration-300">
                <h3 class="text-xl italic font-extralight text-gray-800 mb-2">Projeto 2</h3>
                <p class="text-gray-600">Descrição breve do Projeto 2.</p>
            </div>
            <div class="w-3/4 p-6 border border-gray-300 rounded-lg shadow-lg hover:shadow-xl transition-shadow duration-300">
                <h3 class="text-xl italic font-extralight text-gray-800 mb-2">Projeto 3</h3>
                <p class="text-gray-600">Descrição breve do Projeto 3.</p>
            </div>
        </div>
    </section>

    <section id="contato">
        <div class="flex justify-center items-center mt-20 mb-20">
            <h2 class="text-3xl italic font-extralight text-gray-900">Contato</h2>
        </div>
        <div class="flex flex-col items-center justify-center space-y-4 mb-40">
            <Input id="nome" label="Nome" placeholder="Seu nome" class="w-96" />
            <Input id="email" label="Email" type="email" placeholder="Seu email" class="w-96" />
            <Input id="mensagem" label="Mensagem" placeholder="Sua mensagem" class="w-96" />
            <button class="mt-8 px-20 py-2 bg-gray-900 text-white rounded-lg hover:bg-gray-700 transition-colors duration-300">
                Enviar
            </button>
        </div>
    </section>
</template>