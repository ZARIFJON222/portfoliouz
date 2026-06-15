<template>
  <div
    :class="[
      'min-h-screen font-sans selection:bg-[#38bdf8]/30 selection:text-[#38bdf8] transition-colors duration-300',
      isDark ? 'bg-[#030a16] text-white' : 'bg-slate-50 text-slate-900',
    ]"
  >
    <header
      :class="[
        'sticky top-0 z-50 backdrop-blur-md border-b transition-colors duration-300',
        isDark
          ? 'bg-[#030a16]/80 border-gray-950/50'
          : 'bg-white/80 border-slate-200',
      ]"
    >
      <div
        class="flex items-center justify-between px-6 py-4 max-w-7xl w-full mx-auto"
      >
        <div class="flex items-center space-x-2">
          <div class="h-10 w-auto max-w-[180px] flex items-center">
            <svg
              xmlns="http://www.w3.org/2000/svg"
              viewBox="0 0 800 450"
              class="w-full h-full"
            >
              <defs>
                <linearGradient
                  id="cyanBlueGrad"
                  x1="0%"
                  y1="0%"
                  x2="100%"
                  y2="100%"
                >
                  <stop offset="0%" stop-color="#5beade" />
                  <stop offset="40%" stop-color="#2ba6df" />
                  <stop offset="100%" stop-color="#1167b1" />
                </linearGradient>
              </defs>
              <g fill="none">
                <g transform="translate(60, 40)">
                  <polygon
                    points="150,20 280,95 280,245 150,320 20,245 20,95"
                    stroke="url(#cyanBlueGrad)"
                    stroke-width="5"
                    stroke-linejoin="round"
                  />
                  <path
                    d="M150,20 L150,320 M20,95 L280,245 M20,245 L280,95 M150,20 L20,245 L280,245 Z M150,320 L20,95 L280,95 Z"
                    stroke="url(#cyanBlueGrad)"
                    stroke-width="2"
                    stroke-opacity="0.7"
                  />
                  <polygon
                    points="150,55 250,112 250,228 150,285 50,228 50,112"
                    stroke="url(#cyanBlueGrad)"
                    stroke-width="3"
                    stroke-linejoin="round"
                  />
                </g>
                <g
                  fill="url(#cyanBlueGrad)"
                  font-family="Arial, Helvetica, sans-serif"
                  font-weight="bold"
                >
                  <text x="380" y="170" font-size="76" letter-spacing="1">
                    Zarifjon
                  </text>
                  <text x="380" y="260" font-size="76" letter-spacing="1">
                    Zokirov
                  </text>
                </g>
              </g>
            </svg>
          </div>
        </div>

        <nav
          :class="[
            'hidden md:flex space-x-8 text-sm font-medium transition-colors duration-300',
            isDark ? 'text-[#94a3b8]' : 'text-slate-600',
          ]"
        >
          <a
            href="#about"
            :class="isDark ? 'hover:text-white' : 'hover:text-black'"
            >{{ t("nav.about") }}</a
          >
          <a
            href="#experience"
            :class="isDark ? 'hover:text-white' : 'hover:text-black'"
            >{{ t("nav.experience") }}</a
          >
          <a
            href="#projects"
            :class="isDark ? 'hover:text-white' : 'hover:text-black'"
            >{{ t("nav.projects") }}</a
          >
          <a
            href="#articles"
            :class="isDark ? 'hover:text-white' : 'hover:text-black'"
            >{{ t("nav.articles") }}</a
          >
          <a
            href="#contact"
            :class="isDark ? 'hover:text-white' : 'hover:text-black'"
            >{{ t("nav.contact") }}</a
          >
        </nav>

        <div class="flex items-center space-x-4">
          <button
            @click="toggleMode"
            :class="[
              'p-2 rounded-lg transition-colors',
              isDark
                ? 'text-gray-400 hover:text-white hover:bg-slate-900'
                : 'text-slate-600 hover:text-black hover:bg-slate-200',
            ]"
          >
            <svg
              v-if="isDark"
              class="w-5 h-5"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364-6.364l-.707.707M6.343 17.657l-.707.707m12.728 0l-.707-.707M6.343 6.343l-.707-.707M14.95 11.95a3 3 0 11-4 4 3 3 0 014-4z"
              />
            </svg>
            <svg
              v-else
              class="w-5 h-5"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z"
              />
            </svg>
          </button>

          <div class="relative">
            <select
              v-model="currentLang"
              :class="[
                'appearance-none bg-transparent text-sm font-medium pr-6 pl-2 py-1 rounded cursor-pointer border focus:outline-none transition-colors duration-300',
                isDark
                  ? 'text-gray-400 border-slate-800 bg-[#030a16]'
                  : 'text-slate-700 border-slate-300 bg-white',
              ]"
            >
              <option value="uz">UZ</option>
              <option value="ru">RU</option>
              <option value="en">EN</option>
            </select>
            <div
              class="pointer-events-none absolute inset-y-0 right-0 flex items-center pr-1 text-gray-400"
            >
              <svg
                class="h-4 w-4"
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
            </div>
          </div>
        </div>
      </div>
    </header>

    <section
      :class="[
        'min-h-[calc(100vh-73px)] flex flex-col items-center justify-center text-center px-4 max-w-4xl mx-auto -mt-10 transition-colors duration-300',
        isDark ? 'HeroGradientDark' : 'HeroGradientLight',
      ]"
    >
      <span
        class="text-[#00f2fe] font-medium text-sm md:text-base tracking-wide mb-4"
        >{{ t("hero.hello") }}</span
      >
      <h1
        :class="[
          'text-5xl md:text-7xl font-bold tracking-tight mb-6',
          isDark ? 'text-white' : 'text-slate-900',
        ]"
      >
        Zarifjon
      </h1>
      <h2
        class="text-[#00f2fe] text-xl md:text-2xl font-medium tracking-wide mb-8"
      >
        {{ t("hero.role") }}
      </h2>
      <p
        :class="[
          'text-sm md:text-base max-w-2xl leading-relaxed mb-10',
          isDark ? 'text-gray-400' : 'text-slate-600',
        ]"
      >
        {{ t("hero.skills") }}
      </p>
      <div class="flex flex-col sm:flex-row items-center gap-4 justify-center">
        <a
          href="#projects"
          class="bg-[#38bdf8] hover:bg-[#0ea5e9] text-gray-950 font-bold px-7 py-3 rounded-full transition-all flex items-center gap-2 shadow-lg shadow-[#38bdf8]/10 text-sm"
        >
          {{ t("hero.viewProjects") }}
          <svg
            class="w-4 h-4"
            fill="none"
            stroke="currentColor"
            stroke-width="2.5"
            viewBox="0 0 24 24"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              d="M13.5 4.5L21 12m0 0l-7.5 7.5M21 12H3"
            />
          </svg>
        </a>
        <a
          href="https://t.me/th3doza"
          target="_blank"
          :class="[
            'px-8 py-3 rounded-full transition-colors text-sm font-medium border',
            isDark
              ? 'border-slate-800 bg-[#071324]/80 text-white hover:border-slate-700'
              : 'border-slate-200 bg-white text-slate-800 hover:bg-slate-100',
          ]"
        >
          {{ t("hero.contact") }}
        </a>
      </div>
    </section>

    <section
      id="about"
      :class="[
        'py-24 px-6 md:px-12 border-t transition-colors duration-300',
        isDark ? 'border-gray-950/50' : 'border-slate-200',
      ]"
    >
      <div
        class="max-w-7xl mx-auto grid grid-cols-1 lg:grid-cols-2 gap-12 items-center"
      >
        <div class="space-y-6 order-2 lg:order-1">
          <h2
            :class="[
              'text-3xl md:text-4xl font-bold tracking-tight',
              isDark ? 'text-white' : 'text-slate-900',
            ]"
          >
            {{ t("about.title") }}
          </h2>
          <div
            :class="[
              'space-y-4 text-sm md:text-base leading-relaxed',
              isDark ? 'text-gray-400' : 'text-slate-600',
            ]"
          >
            <p>{{ t("about.p1") }}</p>
            <p>{{ t("about.p2") }}</p>
          </div>
          <div class="pt-4">
            <h3
              :class="[
                'font-semibold text-sm md:text-base mb-4 tracking-wide',
                isDark ? 'text-white' : 'text-slate-800',
              ]"
            >
              {{ t("about.techTitle") }}
            </h3>
            <div class="flex flex-wrap gap-2.5">
              <span
                v-for="tech in technologies"
                :key="tech"
                :class="[
                  'px-4 py-1.5 rounded-full text-xs md:text-sm font-medium cursor-default transition-all border',
                  isDark
                    ? 'bg-[#071931] text-[#51ffcb] border-[#102a45] hover:border-[#51ffcb]/40'
                    : 'bg-slate-100 text-slate-800 border-slate-200 hover:border-slate-400',
                ]"
              >
                {{ tech }}
              </span>
            </div>
          </div>
        </div>
        <div class="flex justify-center lg:justify-end order-1 lg:order-2">
          <div
            :class="[
              'relative max-w-md w-full aspect-square overflow-hidden rounded-2xl border shadow-2xl transition-colors duration-300',
              isDark
                ? 'border-gray-900 bg-[#06152d]'
                : 'border-slate-200 bg-slate-100',
            ]"
          >
            <img
              src="https://mavlonyusuf.uz/_next/image?url=%2F_next%2Fstatic%2Fmedia%2Fme.ee8229b3.jpg&w=640&q=75"
              alt="Profile"
              class="w-full h-full object-cover object-top filter contrast-105"
            />
          </div>
        </div>
      </div>
    </section>

    <section
      id="experience"
      :class="[
        'py-24 px-6 md:px-12 border-t transition-colors duration-300',
        isDark ? 'border-gray-950/50' : 'border-slate-200',
      ]"
    >
      <div class="max-w-4xl mx-auto text-center mb-16">
        <h2
          :class="[
            'text-3xl md:text-4xl font-bold mb-2',
            isDark ? 'text-white' : 'text-slate-900',
          ]"
        >
          {{ t("experience.title") }}
        </h2>
        <p class="text-[#00f2fe] text-sm tracking-wider uppercase font-medium">
          {{ t("experience.subtitle") }}
        </p>
      </div>
      <div
        :class="[
          'max-w-3xl mx-auto relative border-l ml-4 md:mx-auto transition-colors duration-300',
          isDark ? 'border-slate-800' : 'border-slate-200',
        ]"
      >
        <div
          v-for="(exp, index) in localizedExperiences"
          :key="index"
          class="mb-10 last:mb-0 pl-6 relative"
        >
          <span
            class="absolute -left-[6.5px] top-1.5 bg-[#51ffcb] h-3 w-3 rounded-full border-4"
            :class="isDark ? 'border-[#030a16]' : 'border-slate-50'"
          ></span>
          <div
            :class="[
              'border rounded-xl p-6 transition-all',
              isDark
                ? 'bg-[#06152d]/40 border-gray-900/60 hover:border-slate-800'
                : 'bg-white border-slate-200 hover:border-slate-300 shadow-sm',
            ]"
          >
            <div
              class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-3"
            >
              <h3
                :class="[
                  'text-lg md:text-xl font-bold',
                  isDark ? 'text-white' : 'text-slate-900',
                ]"
              >
                {{ exp.role }}
              </h3>
              <span
                :class="[
                  'text-xs md:text-sm whitespace-nowrap px-3 py-1 rounded-md border',
                  isDark
                    ? 'text-gray-400 bg-slate-900/50 border-slate-800/40'
                    : 'text-slate-600 bg-slate-100 border-slate-200',
                ]"
                >{{ exp.period }}</span
              >
            </div>
            <div
              class="flex flex-wrap items-center gap-2 mb-4 text-xs md:text-sm"
            >
              <span class="text-[#51ffcb] font-semibold text-base">{{
                exp.company
              }}</span>
              <span
                class="bg-[#51ffcb]/10 text-[#51ffcb] text-[11px] px-2.5 py-0.5 rounded font-bold uppercase tracking-wider"
                >{{ exp.type }}</span
              >
              <span class="text-gray-400">•</span>
              <span :class="isDark ? 'text-gray-400' : 'text-slate-500'">{{
                exp.location
              }}</span>
            </div>
            <p
              :class="[
                'text-sm leading-relaxed',
                isDark ? 'text-slate-400' : 'text-slate-600',
              ]"
            >
              {{ exp.description }}
            </p>
          </div>
        </div>
      </div>
    </section>

    <section
      id="projects"
      :class="[
        'py-24 px-6 md:px-12 border-t transition-colors duration-300',
        isDark ? 'border-gray-950/50' : 'border-slate-200',
      ]"
    >
      <div class="max-w-7xl mx-auto flex items-end justify-between mb-12">
        <div>
          <h2
            :class="[
              'text-3xl md:text-4xl font-bold mb-2',
              isDark ? 'text-white' : 'text-slate-900',
            ]"
          >
            {{ t("projects.title") }}
          </h2>
          <p :class="['text-sm', isDark ? 'text-gray-400' : 'text-slate-500']">
            {{ t("projects.subtitle") }}
          </p>
        </div>
      </div>
      <div
        class="max-w-7xl mx-auto grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6"
      >
        <div
          v-for="(project, index) in localizedProjects"
          :key="index"
          :class="[
            'border rounded-xl overflow-hidden flex flex-col justify-between hover:-translate-y-1 duration-300 transition-all',
            isDark
              ? 'bg-[#06152d]/30 border-gray-900 hover:border-slate-800'
              : 'bg-white border-slate-200 hover:border-slate-300 shadow-sm',
          ]"
        >
          <div
            :class="[
              'aspect-[16/10] w-full flex items-center justify-center border-b font-mono text-xs',
              isDark
                ? 'bg-[#0d1f38] border-gray-950 text-slate-500'
                : 'bg-slate-100 border-slate-200 text-slate-400',
            ]"
          >
            <span>{{ project.title }} Preview Image</span>
          </div>
          <div class="p-5 flex-grow flex flex-col justify-between">
            <div>
              <div class="flex items-center gap-2 mb-3">
                <h3
                  :class="[
                    'text-lg font-bold',
                    isDark ? 'text-white' : 'text-slate-900',
                  ]"
                >
                  {{ project.title }}
                </h3>
                <span
                  class="bg-[#51ffcb]/10 text-[#51ffcb] text-[10px] uppercase tracking-wide px-2 py-0.5 rounded font-bold"
                  >{{ project.badge }}</span
                >
              </div>
              <p
                :class="[
                  'text-xs md:text-sm leading-relaxed mb-5',
                  isDark ? 'text-slate-400' : 'text-slate-600',
                ]"
              >
                {{ project.description }}
              </p>
            </div>
            <div>
              <div class="flex flex-wrap gap-1.5 mb-4">
                <span
                  v-for="tech in project.techs"
                  :key="tech"
                  :class="[
                    'px-2.5 py-1 rounded-md text-[11px] font-medium border',
                    isDark
                      ? 'bg-[#0b1e36] text-slate-300 border-slate-800/60'
                      : 'bg-slate-50 text-slate-600 border-slate-200',
                  ]"
                >
                  {{ tech }}
                </span>
              </div>
              <a
                :href="project.link"
                class="text-[#51ffcb] hover:text-[#3ee6b5] text-xs font-semibold flex items-center gap-1"
              >
                {{ t("projects.live") }} &rarr;
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section
      id="articles"
      :class="[
        'py-24 px-6 md:px-12 border-t transition-colors duration-300',
        isDark ? 'border-gray-950/50' : 'border-slate-200',
      ]"
    >
      <div class="max-w-7xl mx-auto flex items-end justify-between mb-12">
        <div>
          <h2
            :class="[
              'text-3xl md:text-4xl font-bold mb-2',
              isDark ? 'text-white' : 'text-slate-900',
            ]"
          >
            {{ t("articles.title") }}
          </h2>
          <p :class="['text-sm', isDark ? 'text-gray-400' : 'text-slate-500']">
            {{ t("articles.subtitle") }}
          </p>
        </div>
      </div>
      <div class="max-w-7xl mx-auto grid grid-cols-1 md:grid-cols-2 gap-6">
        <div
          v-for="(article, index) in localizedArticles"
          :key="index"
          :class="[
            'border rounded-xl p-6 flex flex-col justify-between transition-colors',
            isDark
              ? 'bg-[#06152d]/30 border-gray-900 hover:border-slate-800'
              : 'bg-white border-slate-200 hover:border-slate-300 shadow-sm',
          ]"
        >
          <div>
            <span
              class="inline-block bg-[#51ffcb]/10 text-[#51ffcb] text-[10px] font-bold uppercase tracking-wider px-2.5 py-0.5 rounded mb-4"
              >{{ article.tag }}</span
            >
            <h3
              :class="[
                'text-lg md:text-xl font-bold mb-3 cursor-pointer transition-colors hover:text-[#00f2fe]',
                isDark ? 'text-white' : 'text-slate-900',
              ]"
            >
              {{ article.title }}
            </h3>
            <p
              :class="[
                'text-xs md:text-sm leading-relaxed mb-6',
                isDark ? 'text-slate-400' : 'text-slate-600',
              ]"
            >
              {{ article.excerpt }}
            </p>
          </div>
          <span
            :class="[
              'text-xs font-medium',
              isDark ? 'text-slate-500' : 'text-slate-400',
            ]"
            >{{ article.date }}</span
          >
        </div>
      </div>
    </section>

    <section
      id="contact"
      :class="[
        'py-24 px-6 md:px-12 border-t text-center transition-colors duration-300',
        isDark ? 'border-gray-950/50' : 'border-slate-200',
      ]"
    >
      <div class="max-w-3xl mx-auto mb-12">
        <h2
          :class="[
            'text-3xl md:text-5xl font-bold mb-4',
            isDark ? 'text-white' : 'text-slate-900',
          ]"
        >
          {{ t("contact.title") }}
        </h2>
        <p
          :class="[
            'text-sm md:text-base',
            isDark ? 'text-slate-400' : 'text-slate-600',
          ]"
        >
          {{ t("contact.subtitle") }}
        </p>
      </div>
      <div
        class="max-w-2xl mx-auto grid grid-cols-1 sm:grid-cols-2 gap-4 mb-10"
      >
        <div
          :class="[
            'border rounded-xl p-5 flex items-center gap-4 text-left transition-colors',
            isDark
              ? 'bg-[#06152d]/40 border-gray-900'
              : 'bg-white border-slate-200 shadow-sm',
          ]"
        >
          <div class="p-3 bg-[#51ffcb]/10 rounded-lg text-[#51ffcb]">
            <svg
              class="w-6 h-6"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"
              />
            </svg>
          </div>
          <div>
            <span class="text-slate-500 text-xs block mb-0.5">{{
              t("contact.email")
            }}</span>
            <a
              href="mailto:zarifjon183@gmail.com"
              :class="[
                'font-medium text-sm md:text-base hover:underline',
                isDark ? 'text-white' : 'text-slate-900',
              ]"
              >zarifjon183@gmail.com</a
            >
          </div>
        </div>
        <div
          :class="[
            'border rounded-xl p-5 flex items-center gap-4 text-left transition-colors',
            isDark
              ? 'bg-[#06152d]/40 border-gray-900'
              : 'bg-white border-slate-200 shadow-sm',
          ]"
        >
          <div class="p-3 bg-[#00f2fe]/10 rounded-lg text-[#00f2fe]">
            <svg
              class="w-6 h-6"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"
              />
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"
              />
            </svg>
          </div>
          <div>
            <span class="text-slate-500 text-xs block mb-0.5">{{
              t("contact.addressTitle")
            }}</span>
            <span
              :class="[
                'font-medium text-sm md:text-base',
                isDark ? 'text-white' : 'text-slate-900',
              ]"
              >{{ t("contact.address") }}</span
            >
          </div>
        </div>
      </div>
      <a
        href="https://t.me/th3doza"
        target="_blank"
        class="bg-[#51ffcb] hover:bg-[#3ee6b5] text-gray-990 font-bold px-8 py-3.5 rounded-xl transition-all inline-flex items-center gap-2 text-sm shadow-sm"
      >
        <svg
          class="w-4 h-4 rotate-45"
          fill="none"
          stroke="currentColor"
          stroke-width="2.5"
          viewBox="0 0 24 24"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            d="M12 19l9 2-9-18-9 18 9-2zm0 0v-8"
          />
        </svg>
        {{ t("contact.sendMessage") }}
      </a>
    </section>

    <footer
      :class="[
        'border-t py-16 px-6 md:px-12 text-sm transition-colors duration-300',
        isDark
          ? 'bg-[#020710] border-gray-950 text-slate-400'
          : 'bg-slate-100 border-slate-200 text-slate-600',
      ]"
    >
      <div
        class="max-w-7xl mx-auto grid grid-cols-1 md:grid-cols-3 gap-12 items-start"
      >
        <div class="space-y-4">
          <div class="h-6 w-auto max-w-[120px] flex items-center">
            <svg
              xmlns="http://www.w3.org/2000/svg"
              viewBox="0 0 800 450"
              class="w-full h-full"
            >
              <g fill="none">
                <g transform="translate(60, 40)">
                  <polygon
                    points="150,20 280,95 280,245 150,320 20,245 20,95"
                    stroke="url(#cyanBlueGrad)"
                    stroke-width="5"
                    stroke-linejoin="round"
                  />
                </g>
                <g
                  fill="url(#cyanBlueGrad)"
                  font-family="Arial, Helvetica, sans-serif"
                  font-weight="bold"
                >
                  <text x="380" y="170" font-size="76">Zarifjon</text>
                  <text x="380" y="260" font-size="76">Zokirov</text>
                </g>
              </g>
            </svg>
          </div>
          <p class="leading-relaxed max-w-xs text-xs md:text-sm">
            {{ t("footer.desc") }}
          </p>
        </div>
        <div class="flex flex-col space-y-3">
          <span
            :class="[
              'font-bold uppercase tracking-wider text-xs',
              isDark ? 'text-white' : 'text-slate-900',
            ]"
            >{{ t("footer.sections") }}</span
          >
          <a
            href="#about"
            :class="isDark ? 'hover:text-white' : 'hover:text-black'"
            >{{ t("nav.about") }}</a
          >
          <a
            href="#experience"
            :class="isDark ? 'hover:text-white' : 'hover:text-black'"
            >{{ t("nav.experience") }}</a
          >
          <a
            href="#projects"
            :class="isDark ? 'hover:text-white' : 'hover:text-black'"
            >{{ t("nav.projects") }}</a
          >
        </div>
        <div class="flex flex-col space-y-3">
          <span
            :class="[
              'font-bold uppercase tracking-wider text-xs',
              isDark ? 'text-white' : 'text-slate-900',
            ]"
            >{{ t("footer.resources") }}</span
          >
          <a
            href="#articles"
            :class="isDark ? 'hover:text-white' : 'hover:text-black'"
            >{{ t("nav.articles") }}</a
          >
          <a
            href="#contact"
            :class="isDark ? 'hover:text-white' : 'hover:text-black'"
            >{{ t("nav.contact") }}</a
          >
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { ref, computed } from "vue";

const isDark = ref(true);
const currentLang = ref("uz");

const toggleMode = () => {
  isDark.value = !isDark.value;
};

const translations = {
  uz: {
    nav: {
      about: "Men haqimda",
      experience: "Tajriba",
      projects: "Loyihalar",
      articles: "Maqolalar",
      contact: "Aloqa",
    },
    hero: {
      hello: "Salom, men",
      role: "Junior Frontend dasturchi",
      skills:
        "Html, Css, JavaScript, Vue.js, React.js, Tailwind CSS, Bootstrap kabi texnologiyalarni bilaman.",
      viewProjects: "Loyihalarimni ko'rish",
      contact: "Bog'lanish",
    },
    about: {
      title: "Men haqimda",
      p1: "Men Zarifjon — 1.5 + yillik tajribaga ega Junior Frontend dasturchiman. Asosan Html 5, Css 3, JavaScript, Vue.js texnologiyalarida ishlayman va production darajasidagi web ilovalarni yaratishga ixtisoslashganman.",
      p2: "Hozirda ozim turli startaplar va loyihalarda ishlayman, shuningdek, o'zimni rivojlantirish va yangi texnologiyalarni o'rganishga intilaman. Mening maqsadim — foydalanuvchi uchun qulay va samarali web ilovalarni yaratish.",
      techTitle: "Ishlaydigan texnologiyalarim:",
    },
    experience: { title: "Tajriba", subtitle: "O`rganish faoliyatim" },
    projects: {
      title: "Loyihalar",
      subtitle: "So'nggi ishlarim",
      live: "Jonli ko'rish",
    },
    articles: { title: "Maqolalar", subtitle: "Dasturlash haqida fikrlarim" },
    contact: {
      title: "Bog'lanish",
      subtitle:
        "Men bilan bog'laning! Savollaringiz yoki takliflaringiz bo'lsa, bemalol yozing.",
      email: "Elektron pochta",
      addressTitle: "Manzil",
      address: "Qo'qon, Farg'ona, O'zbekiston",
      sendMessage: "Xabar yuborish",
    },
    footer: {
      desc: "Vue 3 va zamonaviy frontend texnologiyalari yordamida ajoyib raqamli tajribalar yaratuvchi Junior Frontend dasturchi.",
      sections: "Bo'limlar",
      resources: "Manbalar",
    },
  },
  ru: {
    nav: {
      about: "О себе",
      experience: "Опыт",
      projects: "Проекты",
      articles: "Статьи",
      contact: "Контакты",
    },
    hero: {
      hello: "Привет, я",
      role: "Junior Frontend разработчик",
      skills:
        "Владею такими технологиями, как Html, Css, JavaScript, Vue.js, React.js, Tailwind CSS, Bootstrap.",
      viewProjects: "Посмотреть проекты",
      contact: "Связаться",
    },
    about: {
      title: "О себе",
      p1: "Я Зарифджон — Junior Frontend разработчик с опытом более 1.5 лет. В основном работаю с технологиями Html 5, Css 3, JavaScript, Vue.js и специализируюсь на создании веб-приложений уровня production.",
      p2: "В настоящее время работаю в различных стартапах и проектах, а также стремлюсь к саморазвитию и изучению новых технологий. Моя цель — создание удобных и эффективных веб-приложений для пользователей.",
      techTitle: "Технологии, с которыми я работаю:",
    },
    experience: { title: "Опыт", subtitle: "Моя история обучения" },
    projects: {
      title: "Проекты",
      subtitle: "Мои последние работы",
      live: "Живой просмотр",
    },
    articles: { title: "Статьи", subtitle: "Мои мысли о программировании" },
    contact: {
      title: "Контакты",
      subtitle:
        "Свяжитесь со мной! Если у вас есть вопросы или предложения, пишите.",
      email: "Электронная почта",
      addressTitle: "Адрес",
      address: "Коканд, Фергана, Узбекистан",
      sendMessage: "Отправить сообщение",
    },
    footer: {
      desc: "Junior Frontend разработчик, создающий потрясающие цифровые интерфейсы с помощью Vue 3 и современных технологий.",
      sections: "Разделы",
      resources: "Ресурсы",
    },
  },
  en: {
    nav: {
      about: "About",
      experience: "Experience",
      projects: "Projects",
      articles: "Articles",
      contact: "Contact",
    },
    hero: {
      hello: "Hello, I am",
      role: "Junior Frontend Developer",
      skills:
        "I know technologies like Html, Css, JavaScript, Vue.js, React.js, Tailwind CSS, Bootstrap.",
      viewProjects: "View My Projects",
      contact: "Contact Me",
    },
    about: {
      title: "About Me",
      p1: "I am Zarifjon — a Junior Frontend developer with 1.5+ years of experience. I mainly work with Html 5, Css 3, JavaScript, Vue.js and specialize in creating production-grade web applications.",
      p2: "Currently, I work on various startups and projects, and I am also committed to self-development and learning new technologies. My goal is to create user-friendly and efficient web applications.",
      techTitle: "Technologies I work with:",
    },
    experience: { title: "Experience", subtitle: "My learning journey" },
    projects: {
      title: "Projects",
      subtitle: "Recent works",
      live: "Live Preview",
    },
    articles: { title: "Articles", subtitle: "My thoughts on programming" },
    contact: {
      title: "Contact",
      subtitle:
        "Get in touch! If you have any questions or suggestions, feel free to write.",
      email: "Email",
      addressTitle: "Address",
      address: "Kokand, Fergana, Uzbekistan",
      sendMessage: "Send Message",
    },
    footer: {
      desc: "Junior Frontend developer creating amazing digital experiences using Vue 3 and modern frontend technologies.",
      sections: "Sections",
      resources: "Resources",
    },
  },
};

const t = (path) => {
  return (
    path
      .split(".")
      .reduce((obj, key) => obj && obj[key], translations[currentLang.value]) ||
    ""
  );
};

const technologies = ref([
  "HTML 5",
  "CSS 3",
  "Tailwind CSS",
  "JavaScript",
  "Vue.js",
  "Bootstrap",
]);

const localizedExperiences = computed(() => {
  const desc = {
    uz: "It-line o`quv markazida Frontend Dasturchi sifatida oqiganman.O`qishim davomida HTML, CSS, JavaScript, Vue.js va Tailwind CSS kabi texnologiyalarni o`rganganman. O`quv markazida amaliy loyihalar ustida ishlash imkoniyatiga ega bo`ldim...",
    ru: "Я учился на Frontend-разработчика в учебном центре It-line. За время обучения изучил HTML, CSS, JavaScript, Vue.js и Tailwind CSS. Имел возможность работать над практическими проектами...",
    en: "I studied as a Frontend Developer at the It-line training center. During my studies, I learned HTML, CSS, JavaScript, Vue.js, and Tailwind CSS. I had the opportunity to work on practical projects...",
  };
  return [
    {
      role:
        currentLang.value === "uz"
          ? "Frontend Dasturchi"
          : currentLang.value === "ru"
            ? "Frontend Разработчик"
            : "Frontend Developer",
      period: "2025-2026",
      company: "It-line",
      type: "Full-time",
      location:
        currentLang.value === "uz"
          ? "Qo'qon, Farg'ona"
          : currentLang.value === "ru"
            ? "Коканд, Фергана"
            : "Kokand, Fergana",
      description: desc[currentLang.value],
    },
  ];
});

const localizedProjects = computed(() => {
  const desc = {
    p1: {
      uz: "Turli imtihonlar uchun AI baholash bilan mock test platformasi: IELTS, CEFR, DTM va boshqalar.",
      ru: "Платформа имитационного тестирования с оценкой ИИ для различных экзаменов: IELTS, CEFR, DTM и др.",
      en: "Mock test platform with AI evaluation for various exams: IELTS, CEFR, DTM, and others.",
    },
    p2: {
      uz: "Ishlab chiqarish uchun universal ERP tizimi. 6 ta integratsiyalangan modul: HR va tabel, ombor va...",
      ru: "Универсальная ERP-система для производства. 6 интегрированных модулей: HR, табель, склад и...",
      en: "Universal ERP system for production. 6 integrated modules: HR and timesheet, warehouse and...",
    },
    p3: {
      uz: "O'zbekistondagi 500+ kompaniyadan chegirmalarni yig'uvchi Telegram Mini App.",
      ru: "Telegram Mini App, собирающее скидки от 500+ компаний в Узбекистане.",
      en: "Telegram Mini App collecting discounts from 500+ companies in Uzbekistan.",
    },
  };
  return [
    {
      title: "MockSpace",
      badge: "Startup",
      description: desc.p1[currentLang.value],
      techs: ["Vue 3", "Vite", "TypeScript"],
      link: "#projects",
    },
    {
      title: "Tizimly",
      badge: "Startup",
      description: desc.p2[currentLang.value],
      techs: ["Vue 3", "Nuxt 3", "TypeScript"],
      link: "#projects",
    },
    {
      title: "ChegirmaGo",
      badge: "Startup",
      description: desc.p3[currentLang.value],
      techs: ["Vue 3", "Vite", "TypeScript"],
      link: "#projects",
    },
  ];
});

const localizedArticles = computed(() => {
  const data = {
    a1: {
      uz: "Learning Go: O'rnatish va Go Vositalari",
      ru: "Learning Go: Установка и инструменты Go",
      en: "Learning Go: Installation and Go Tools",
    },
    exc1: {
      uz: "Jon Bodnerning 'Learning Go' kitobidan o'rganish bo'limi bo'yicha xulosalar...",
      ru: "Выводы по разделу обучения из книги Джона Боднера 'Learning Go'...",
      en: "Conclusions from the learning section of Jon Bodner's 'Learning Go' book...",
    },
    a2: {
      uz: "Learning Go: Ma'lumot Turlari (Types)",
      ru: "Learning Go: Типы данных (Types)",
      en: "Learning Go: Data Types (Types)",
    },
    exc2: {
      uz: "Jon Bodnerning 'Learning Go' kitobidan ma'lumot turlari bo'yicha xulosalar...",
      ru: "Выводы по типам данных из книги Джона Боднера 'Learning Go'...",
      en: "Conclusions on data types from Jon Bodner's 'Learning Go' book...",
    },
  };
  return [
    {
      tag: "golang",
      title: data.a1[currentLang.value],
      excerpt: data.exc1[currentLang.value],
      date: "19.12.2025",
    },
    {
      tag: "golang",
      title: data.a2[currentLang.value],
      excerpt: data.exc2[currentLang.value],
      date: "19.12.2025",
    },
  ];
});
</script>

<style scoped>
html {
  scroll-behavior: smooth;
}
@media (prefers-reduced-motion: no-preference) {
  html {
    scroll-behavior: smooth;
    transition: all 0.8s ease-in-out;
  }
}
.HeroGradientDark {
  background: radial-gradient(circle at 50% 40%, #081f3d 0%, #030a16 75%);
}
.HeroGradientLight {
  background: radial-gradient(circle at 50% 40%, #e2f1ff 0%, #f8fafc 75%);
}
</style>
