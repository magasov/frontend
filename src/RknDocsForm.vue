<template>
  <div class="mx-auto">
    <!-- Состояние загрузки -->
    <div v-if="loading" class="flex justify-center items-center py-8">
      <Spinner :loading="true" size="8" container-class="" />
    </div>
    
    <template v-else>
      <div v-if="!hasSubscription" class="rounded-xl p-6 shadow-md bg-white border border-gray-100 h-auto lg:h-48 flex flex-col justify-center">
        <div class="flex flex-col md:flex-row gap-6 items-center">
          <div class="flex-1">
            <h3 class="text-lg font-medium mb-2">Требуется подписка</h3>
            <p class="mb-4 text-sm">Для доступа к генерации документов РКН необходимо оформить подписку.</p>
          </div>
          <div>
            <a
              href="/subscription"
              class="px-4 py-2 bg-mobiz-primary-color text-white rounded-lg hover:bg-mobiz-primary-color-80 text-sm font-medium transition-colors duration-200"
            >
              Оформить подписку
            </a>
          </div>
        </div>
      </div>

      <div v-else-if="!isCompanyInProSlot" class="rounded-xl p-6 shadow-md bg-white border border-gray-100 h-auto  flex flex-col justify-center">
        <div class="flex flex-col md:flex-row gap-6 items-center">
          <div class="flex-1">
            <!-- <h3 class="text-lg font-medium mb-2">Добавьте компанию в PRO слот</h3> -->
            <p class="text-sm">Для доступа к генерации документов РКН компания должна быть в PRO слоте.</p>
          </div>
          <div>
            <button
              @click="openConfirmAssign(currentCompany)"
              class="px-4 py-2 bg-mobiz-primary-color text-white rounded-lg hover:bg-mobiz-primary-color-80 text-sm font-medium transition-colors duration-200"
            >
              Добавить в PRO слот
            </button>
          </div>
        </div>
      </div>

      <div v-else-if="!isStarted" class="text-center flex flex-col justify-center">
        <button
          @click="startQuestionnaire"
          class="bg-mobiz-primary-color hover:bg-mobiz-primary-color-80 text-white font-semibold py-3 px-6 rounded-lg transition-all duration-200 transform hover:scale-105"
        >
          Получить документы
        </button>
      </div>

      <div v-else-if="!isCompleted" class="relative">
        <div v-if="loading" class="flex justify-center items-center py-8">
          <div
            class="animate-spin rounded-full h-8 w-8 border-b-2 border-mobiz-primary-color"
          ></div>
          <span class="ml-3 text-gray-600">Загрузка вопросов...</span>
        </div>

        <div v-if="showStaffPrompt">
          <div class="flex justify-center items-center py-12">
            <div class="max-w-md w-full p-6 bg-white rounded-xl shadow-lg">
              <p class="text-gray-600 mb-6 text-center">Есть ли у вас сотрудники?</p>
              <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                <button
                  @click="handleIpStaffSelection(true)"
                  class="p-4 bg-gray-50 border border-gray-200 rounded-lg hover:bg-gray-100 text-gray-700"
                >
                  Да
                </button>
                <button
                  @click="handleIpStaffSelection(false)"
                  class="p-4 bg-gray-50 border border-gray-200 rounded-lg hover:bg-gray-100 text-gray-700"
                >
                  Нет
                </button>
              </div>
            </div>
          </div>
        </div>

        <div v-else-if="isSelecting">
          <div class="grid grid-cols-1 md:grid-cols-3 gap-2 max-w-6xl mx-auto">
            <button
              v-for="(questionnaire, index) in questionnaires"
              :key="questionnaire.id"
              @click="selectQuestionnaire(questionnaire.id)"
              class="group p-8 bg-white rounded-2xl border-2 border-gray-100 hover:border-mobiz-primary-color hover:shadow-xl transition-all duration-300 transform hover:-translate-y-1 flex flex-col items-center text-center relative overflow-hidden"
            >
              <!-- Gradient background effect -->
              <div class="absolute inset-0 bg-gradient-to-br from-transparent to-mobiz-primary-color/5 opacity-0 group-hover:opacity-100 transition-opacity duration-300"></div>
              
              <!-- Icon container with gradient -->
              <div class="relative w-16 h-16 custom-gradient rounded-2xl flex items-center justify-center mb-5 group-hover:scale-110 transition-transform duration-300 shadow-lg">
                <svg class="w-8 h-8 text-black" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path v-if="index === 0" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16m14 0h2m-2 0h-5m-9 0H3m2 0h5M9 7h1m-1 4h1m-1 4h1" />
                  <path v-else-if="index === 1" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z" />
                  <path v-else stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M21 13.255A23.931 23.931 0 0112 15c-3.183 0-6.22-.62-9-1.745M16 6V4a2 2 0 00-2-2h-4a2 2 0 00-2 2v2m4 6h.01M5 20h14a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
                </svg>
              </div>
              
              <!-- Content -->
              <div class="relative z-10">
                <h4 class="font-bold text-gray-900 mb-2 text-[14px] leading-[15px] group-hover:text-mobiz-primary-color transition-colors duration-200">
                  {{ questionnaire.title }}
                </h4>
                <p class="text-gray-600 text-[10px] leading-none">
                  {{ questionnaire.description }}
                </p>
              </div>
              
              <!-- Hover indicator -->
              <div class="absolute bottom-0 left-1/2 transform -translate-x-1/2 w-0 h-1 bg-mobiz-primary-color group-hover:w-20 transition-all duration-300 rounded-t-full"></div>
            </button>
          </div>
        </div>

        <div v-else>
          <div
            v-if="errorMessage"
            class="bg-red-50 border-l-4 border-red-500 p-4 mb-6 rounded"
          >
            <div class="flex items-center">
              <svg
                class="w-5 h-5 text-red-500 mr-2"
                viewBox="0 0 20 20"
                fill="currentColor"
              >
                <path
                  fill-rule="evenodd"
                  d="M18 10a8 8 0 11-16 0 8 8 0 0116 0zm-7 4a1 1 0 11-2 0 1 1 0 012 0zm-1-9a1 1 0 00-1 1v4a1 1 0 102 0V6a1 1 0 00-1-1z"
                  clip-rule="evenodd"
                />
              </svg>
              <span class="text-sm text-red-700">{{ errorMessage }}</span>
            </div>
          </div>

          <div
            v-if="currentQuestions.length > 0"
            class="flex flex-col gap-4 sm:gap-6"
          >
            <!-- Прогресс-бар -->
            <div
              class="bg-white rounded-xl p-4 sm:p-6 shadow-sm border border-gray-100 mb-4"
            >
              <div class="flex justify-between items-start mb-3 space-x-2">
                <div class="flex-1">
                  <span class="text-sm font-semibold sm:text-lg sm:font-medium">
                    Шаг {{ currentQuestionIndex + 1 }} из {{ totalQuestionsCount }}
                  </span>
                  <p class="text-xs text-gray-500 mt-0.5 sm:leading-tight">
                    {{ getCategoryTitle(currentStep) }}
                  </p>
                </div>
                <div class="flex-1 text-right">
                  <span
                    class="text-sm font-semibold text-mobiz-primary-color sm:text-lg sm:font-medium"
                  >
                    {{ progressPercentage }}%
                  </span>
                  <p class="text-xs text-gray-500 mt-0.5 sm:leading-tight">
                    {{ answeredQuestionsCount }}/{{ totalQuestionsCount }} вопросов
                  </p>
                </div>
              </div>
              <div
                class="w-full bg-gray-100 rounded-full h-1.5 sm:h-2 md:h-3 overflow-hidden"
              >
                <div
                  class="bg-gradient-to-r from-mobiz-primary-color to-blue-600 h-1.5 sm:h-2 md:h-3 rounded-full transition-all duration-300 ease-out"
                  :style="{
                    width: progressPercentage + '%',
                  }"
                ></div>
              </div>
            </div>

            <button
              v-if="!showQuestionPopup"
              class="px-4 py-2 bg-mobiz-primary-color w-max text-white rounded-lg hover:bg-mobiz-primary-color-80 text-sm font-medium disabled:opacity-50 disabled:cursor-not-allowed"
              @click="showQuestionPopup = true"
            >
              Продолжить
            </button>

            <div
              class="fixed inset-0 bg-black/60 flex items-center justify-center z-50"
              v-if="showQuestionPopup"
            >
              <div class="flex w-full justify-center mx-auto gap-6 p-4 sm:p-6">
                <!-- Left  -->
                <div
                  class="hidden lg:block w-80 bg-white rounded-2xl p-6 max-h-[90vh] overflow-y-auto shadow-xl popup-animate"
                  style="scrollbar-width: none; -ms-overflow-style: none"
                >
                  <h3 class="text-xl font-semibold text-gray-900 mb-6">
                    Заполнение анкеты
                  </h3>

                  <div class="space-y-4">
                    <div
                      v-for="index in totalQuestionsCount"
                      :key="`question-${index}`"
                      class="flex items-center gap-4 cursor-pointer"
                      @click="navigateToStep(index - 1)"
                    >
                      <div
                        class="flex items-center justify-center w-8 h-8 rounded-full border-2 transition-all duration-300"
                        :class="
                          currentQuestionIndex >= index - 1
                            ? 'border-mobiz-primary-color bg-mobiz-primary-color text-white'
                            : 'border-gray-300 text-gray-500'
                        "
                      >
                        <svg
                          v-if="currentQuestionIndex > index - 1"
                          class="w-5 h-5"
                          fill="none"
                          stroke="currentColor"
                          viewBox="0 0 24 24"
                        >
                          <path
                            stroke-linecap="round"
                            stroke-linejoin="round"
                            stroke-width="2"
                            d="M5 13l4 4L19 7"
                          />
                        </svg>
                        <span v-else class="text-sm font-medium">{{ index }}</span>
                      </div>
                      <span
                        class="text-sm font-medium"
                        :class="
                          currentQuestionIndex >= index - 1
                            ? 'text-mobiz-primary-color'
                            : 'text-gray-500'
                        "
                        >Шаг {{ index }}</span
                      >
                    </div>
                  </div>
                  <div class="mt-8">
                    <div class="flex items-center justify-between mb-3">
                      <span class="text-sm font-semibold text-gray-600"
                        >Прогресс</span
                      >
                      <span class="text-sm font-semibold text-mobiz-primary-color">
                        {{ progressPercentage }}%
                      </span>
                    </div>
                    <div
                      class="relative h-2 bg-gray-100 rounded-full overflow-hidden"
                    >
                      <div
                        class="absolute top-0 left-0 h-full bg-gradient-to-r from-mobiz-primary-color to-blue-500 rounded-full transition-all duration-500 ease-out"
                        :style="{
                          width: progressPercentage + '%',
                        }"
                      ></div>
                      <div
                        class="absolute top-0 left-0 h-full w-2 bg-white opacity-30 rounded-full animate-pulse"
                        :style="{
                          left: progressPercentage + '%',
                        }"
                      ></div>
                    </div>
                  </div>
                </div>

                <!-- Main Popup Content -->
                <div
                  class="bg-white rounded-2xl p-6 sm:p-8 max-w-lg w-full max-h-[90vh] overflow-y-auto shadow-xl popup-animate relative"
                  style="scrollbar-width: none; -ms-overflow-style: none"
                >
                  <button
                    @click="showQuestionPopup = false"
                    class=" absolute top-4 right-4 text-gray-500 hover:text-gray-700 transition-colors duration-200"
                    aria-label="Закрыть окно"
                  >
                    <svg
                      xmlns="http://www.w3.org/2000/svg"
                      class="h-6 w-6"
                      fill="none"
                      viewBox="0 0 24 24"
                      stroke="currentColor"
                    >
                      <path
                        stroke-linecap="round"
                        stroke-linejoin="round"
                        stroke-width="2"
                        d="M6 18L18 6M6 6l12 12"
                      />
                    </svg>
                  </button>

                  <div v-if="isSelecting" class="space-y-6">
                    <h3 class="text-xl font-semibold text-gray-900 mb-6">Выберите тип вашей организации</h3>
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                      <button
                        v-for="questionnaire in questionnaires"
                        :key="questionnaire.id"
                        @click="selectQuestionnaire(questionnaire.id)"
                        class="p-6 border-2 border-gray-200 rounded-xl hover:border-mobiz-primary-color hover:bg-mobiz-primary-color/5 transition-all duration-200 flex flex-col items-center text-center"
                      >
                        <div class="w-12 h-12 bg-mobiz-primary-color/10 rounded-full flex items-center justify-center mb-4">
                          <svg class="w-6 h-6 text-mobiz-primary-color" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16m14 0h2m-2 0h-5m-9 0H3m2 0h5M9 7h1m-1 4h1m-1 4h1" />
                          </svg>
                        </div>
                        <h4 class="font-semibold text-gray-900 mb-2">{{ questionnaire.title }}</h4>
                        <p class="text-sm text-gray-500">{{ questionnaire.description }}</p>
                      </button>
                    </div>
                  </div>

                  <div v-else>
                    <div class="mb-6 lg:hidden">
                      <div class="flex  pt-5 items-center gap-4">
                        <div class="flex-1 h-2 bg-gray-100 rounded-full overflow-hidden">
                          <div
                            class="h-full bg-gradient-to-r from-mobiz-primary-color to-blue-500 rounded-full transition-all duration-300 ease-out"
                            :style="{
                              width: progressPercentage + '%',
                            }"
                          ></div>
                        </div>
                        <div class="flex items-center gap-2">
                          <span class="text-sm font-semibold text-mobiz-primary-color"
                            >{{ progressPercentage }}%</span
                          >
                          <span class="text-sm text-gray-400">|</span>
                          <span class="text-sm font-medium text-gray-500"
                            >{{ currentQuestionIndex + 1 }}/{{
                              totalQuestionsCount
                            }}</span
                          >
                        </div>
                      </div>
                    </div>

                    <div
                      v-if="errorMessage"
                      class="bg-red-50 border-l-4 border-red-500 p-4 mb-6 rounded-lg flex items-center"
                    >
                      <svg
                        class="w-5 h-5 text-red-500 mr-3"
                        viewBox="0 0 20 20"
                        fill="currentColor"
                      >
                        <path
                          fill-rule="evenodd"
                          d="M18 10a8 8 0 11-16 0 8 8 0 0116 0zm-7 4a1 1 0 11-2 0 1 1 0 012 0zm-1-9a1 1 0 00-1 1v4a1 1 0 102 0V6a1 1 0 00-1-1z"
                          clip-rule="evenodd"
                        />
                      </svg>
                      <span class="text-sm text-red-700">{{ errorMessage }}</span>
                    </div>

                    <div
                      v-if="
                        currentStep !== 2 &&
                        currentStep !== 3 &&
                        currentQuestions.length > 0
                      "
                      class="space-y-6"
                    >
                      <div
                        v-for="(question, questionIndex) in currentQuestions"
                        :key="`question-${currentStep}-${questionIndex}`"
                        class="border-b border-gray-200 pb-4 last:border-b-0"
                      >
                        <h3 class="text-lg font-semibold text-gray-900 mb-2">
                          {{ question.question }}
                        </h3>
                        <p
                          v-if="question.description"
                          class="text-sm text-gray-500 mb-3"
                        >
                          {{ question.description }}
                        </p>
                        <div v-if="question.is_locked" class="bg-gray-50 p-3 rounded-lg text-sm cursor-not-allowed text-gray-600 mb-3">
                          {{ (question.type_answer === 'date' || question.id === 18 || question.key_question === 'date_created') ? formatDateDDMMGG(question.preliminary_answer || question.user_answer) : (question.preliminary_answer || question.user_answer) || 'Не указано' }}
                        </div>
                        <div
                          v-if="!question.is_locked && question.answer_options?.length > 0"
                          class="space-y-2"
                        >
                          <label
                            v-for="(option, optionIndex) in question.answer_options"
                            :key="`option-${currentStep}-${questionIndex}-${optionIndex}`"
                            class="flex items-center cursor-pointer p-3 hover:bg-gray-50 rounded-lg transition-colors duration-200"
                          >
                            <input
                              type="radio"
                              :value="option"
                              v-model="question.user_answer"
                              @change="saveAnswer(question)"
                              :name="`question-${currentStep}-${questionIndex}`"
                              class="w-4 h-4 text-mobiz-primary-color border-gray-300 focus:ring-mobiz-primary-color transition-colors"
                            />
                            <span class="ml-3 text-sm text-gray-700">{{
                              option
                            }}</span>
                          </label>
                        </div>
                        <div
                          v-else-if="
                            !question.is_locked &&
                            (question.type_answer === 'date' || 
                            question.id === 18 ||
                            question.key_question === 'date_created')
                          "
                        >
                          <input
                            v-model="question.user_answer"
                            type="date"
                            class="w-full p-3 border border-gray-300 rounded-lg focus:border-mobiz-primary-color focus:ring-1 focus:ring-mobiz-primary-color transition-colors duration-200 text-sm bg-white"
                            @change="saveAnswer(question)"
                          />
                        </div>
                     <div v-else-if="!question.is_locked && question.type_answer === 'str'">
                      <input
                        v-model="question.user_answer"
                        type="text"
                        class="w-full p-3 border border-gray-300 rounded-lg focus:border-mobiz-primary-color focus:ring-1 focus:ring-mobiz-primary-color transition-colors duration-200 text-sm bg-white"
                        :placeholder="question.examples?.[0] || 'Введите ответ'"
                        @input="saveAnswer(question)"
                      />
                      <div v-if="question.id === 9" class="mt-2">
                        <button
                          @click="setNoSite(question)"
                          class="px-4 py-2 rounded-lg text-sm font-medium transition-colors duration-200"
                          :class="{
                            'bg-mobiz-primary-color text-white hover:bg-mobiz-primary-color-80': question.user_answer === '',
                            'bg-gray-200 text-gray-700 hover:bg-gray-300': question.user_answer !== ''
                          }"
                        >
                          Нет сайта
                        </button>
                      </div>
                    </div>
                        <div v-else-if="!question.is_locked && question.type_answer === 'int'">
                          <input
                            v-model="question.user_answer"
                            type="number"
                            class="w-full p-3 border border-gray-300 rounded-lg focus:border-mobiz-primary-color focus:ring-1 focus:ring-mobiz-primary-color transition-colors duration-200 text-sm bg-white"
                            :placeholder="question.examples?.[0] || 'Введите число'"
                            @input="saveAnswer(question)"
                            inputmode="numeric"
                          />
                        </div>
                        <div
                          v-else-if="!question.is_locked && question.type_answer === 'bool'"
                          class="flex gap-3"
                        >
                          <label
                            class="flex-1 flex items-center cursor-pointer p-3 rounded-lg hover:bg-gray-50 transition-colors duration-200"
                          >
                            <input
                              type="radio"
                              :value="true"
                              v-model="question.user_answer"
                              @change="saveAnswer(question)"
                              :name="`question-bool-${currentStep}-${questionIndex}`"
                              class="w-4 h-4 text-mobiz-primary-color border-gray-300 focus:ring-mobiz-primary-color transition-colors"
                            />
                            <span class="ml-3 text-sm text-gray-700">Да</span>
                          </label>
                          <label
                            class="flex-1 flex items-center cursor-pointer p-3 rounded-lg hover:bg-gray-50 transition-colors duration-200"
                          >
                            <input
                              type="radio"
                              :value="false"
                              v-model="question.user_answer"
                              @change="saveAnswer(question)"
                              :name="`question-bool-${currentStep}-${questionIndex}`"
                              class="w-4 h-4 text-mobiz-primary-color border-gray-300 focus:ring-mobiz-primary-color transition-colors"
                            />
                            <span class="ml-3 text-sm text-gray-700">Нет</span>
                          </label>
                        </div>
                        <div
                          v-else-if="!question.is_locked && question.type_answer === 'list'"
                          class="space-y-3"
                        >
                          <div
                            v-if="question.user_answer?.length > 0"
                            class="flex flex-wrap gap-2"
                          >
                            <div
                              v-for="(item, itemIndex) in question.user_answer"
                              :key="`item-${currentStep}-${questionIndex}-${itemIndex}`"
                              class="inline-flex items-center gap-2 px-3 py-1 bg-mobiz-primary-color text-white rounded-full text-sm font-medium"
                            >
                              <span>{{ item }}</span>
                              <button
                                @click.stop="removeListItem(question, itemIndex)"
                                class="hover:bg-white/20 rounded-full p-1 transition-colors"
                              >
                                <svg
                                  class="w-3 h-3"
                                  fill="none"
                                  stroke="currentColor"
                                  viewBox="0 0 24 24"
                                >
                                  <path
                                    stroke-linecap="round"
                                    stroke-linejoin="round"
                                    stroke-width="2"
                                    d="M6 18L18 6M6 6l12 12"
                                  />
                                </svg>
                              </button>
                            </div>
                          </div>
                          <div class="flex gap-3">
                            <input
                              v-model="question.newItem"
                              type="text"
                              class="flex-1 p-3 border border-gray-300 rounded-lg focus:border-mobiz-primary-color focus:ring-1 focus:ring-mobiz-primary-color transition-colors duration-200 text-sm bg-white"
                              :placeholder="
                                question.examples?.[0] || 'Введите значение'
                              "
                              @keyup.enter="addListItem(question)"
                            />
                            <button
                              @click="addListItem(question)"
                              class="px-4 py-2 bg-mobiz-primary-color text-white rounded-lg hover:bg-mobiz-primary-color-80 transition-colors duration-200 text-sm font-medium"
                            >
                              Добавить
                            </button>
                          </div>
                        </div>
                        <div
                          v-if="question.examples?.length > 0 && !question.is_locked"
                          class="text-sm text-gray-500 mt-2"
                        >
                          <span class="font-medium">Примеры:</span>
                          {{ question.examples.join(", ") }}
                        </div>
                      </div>
                    </div>

                   <div v-else-if="currentStep === 2" class="space-y-6">
                      <div>
                        <h3 class="text-xl font-semibold text-gray-900">Сотрудники</h3>
                        <p class="text-sm text-gray-500 mt-2">
                          Укажите сотрудников и их роли для обработки персональных данных
                        </p>
                      </div>

                      <!-- Прогресс-бар ролей -->
                      <div class="bg-white rounded-lg p-4 border border-gray-200">
                        <div class="flex justify-between text-sm mb-2">
                          <span class="font-semibold text-gray-700">
                            Шаг {{ currentRoleIndex + 1 }} из {{ roleSteps.length }}:
                            {{ roleSteps[currentRoleIndex].title }}
                          </span>
                          <span class="font-semibold text-mobiz-primary-color">
                            {{ Math.round(((currentRoleIndex + 1) / roleSteps.length) * 100) }}%
                          </span>
                        </div>
                        <div class="w-full bg-gray-100 rounded-full h-2 overflow-hidden">
                          <div
                            class="bg-mobiz-primary-color h-2 rounded-full transition-all duration-300"
                            :style="{ width: `${((currentRoleIndex + 1) / roleSteps.length) * 100}%` }"
                          ></div>
                        </div>
                      </div>

                      <!-- Форма добавления/редактирования сотрудника -->
                      <div class="border border-gray-200 rounded-lg p-4 bg-white">
                        <h4 class="font-semibold text-gray-900 mb-4">
                          {{ roleSteps[currentRoleIndex].title }}
                        </h4>

                        <!-- Список сотрудников с возможностью выбора и удаления -->
                        <div v-if="staffList.length > 0" class="mb-4">
                          <label class="block text-sm font-semibold text-gray-700 mb-2">
                            Выберите или удалите сотрудника
                          </label>
                          <div class="space-y-2">
                            <!-- Существующие сотрудники -->
                            <div
                              v-for="(staff, index) in staffList"
                              :key="index"
                              class="flex items-center gap-2"
                            >
                              <button
                                @click="selectExistingStaff(index)"
                                class="flex-1 p-3 text-left bg-white border rounded-lg hover:bg-gray-50 transition-colors text-sm text-gray-700 truncate"
                                :class="{ 'ring-2 ring-mobiz-primary-color border-mobiz-primary-color': selectedStaff === index }"
                              >
                                {{ staff.name }} {{ staff.surname }}
                                <span class="text-gray-500 text-xs">({{ staff.post }})</span>
                              </button>
                              <button
                                @click="removeStaff(index)"
                                class="p-2 text-red-500 hover:bg-red-50 rounded-lg transition-colors"
                                title="Удалить сотрудника"
                              >
                                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
                                </svg>
                              </button>
                            </div>
                          </div>
                        </div>

                        <!-- Форма ввода данных сотрудника -->
                        <div class="space-y-3 mt-4">
                          <div>
                            <label class="block text-sm font-semibold text-gray-700 mb-1">Имя</label>
                            <input
                              v-model="currentName"
                              type="text"
                              class="w-full p-3 border border-gray-300 rounded-lg focus:border-mobiz-primary-color focus:ring-1 focus:ring-mobiz-primary-color transition-colors text-sm bg-white"
                              placeholder="Введите имя"
                            />
                          </div>
                          <div>
                            <label class="block text-sm font-semibold text-gray-700 mb-1">Фамилия</label>
                            <input
                              v-model="currentSurname"
                              type="text"
                              class="w-full p-3 border border-gray-300 rounded-lg focus:border-mobiz-primary-color focus:ring-1 focus:ring-mobiz-primary-color transition-colors text-sm bg-white"
                              placeholder="Введите фамилию"
                            />
                          </div>
                          <div>
                            <label class="block text-sm font-semibold text-gray-700 mb-1">Отчество</label>
                            <input
                              v-model="currentPatronymic"
                              type="text"
                              class="w-full p-3 border border-gray-300 rounded-lg focus:border-mobiz-primary-color focus:ring-1 focus:ring-mobiz-primary-color transition-colors text-sm bg-white"
                              placeholder="Введите отчество (при наличии)"
                            />
                          </div>
                          <div>
                            <label class="block text-sm font-semibold text-gray-700 mb-1">Должность</label>
                            <input
                              v-model="currentPost"
                              type="text"
                              class="w-full p-3 border border-gray-300 rounded-lg focus:border-mobiz-primary-color focus:ring-1 focus:ring-mobiz-primary-color transition-colors text-sm bg-white"
                              placeholder="Введите должность"
                            />
                          </div>
                        </div>

                        <!-- Члены комиссии (только для шага 3) -->
                        <div v-if="currentRoleIndex === 3 && !isSoloStaff" class="mt-6">
                          <h5 class="text-sm font-semibold text-gray-700 mb-2">Члены комиссии</h5>
                          <div class="space-y-2">
                            <label
                              v-for="(staff, index) in staffList"
                              :key="index"
                              class="flex items-center p-3 hover:bg-gray-50 rounded-lg transition-colors"
                            >
                              <input
                                type="checkbox"
                                :value="index"
                                v-model="commissionMembers"
                                :disabled="staff.role.includes('Ответственный за обработку персональных данных')"
                                @change="updateCommission"
                                class="w-4 h-4 text-mobiz-primary-color border-gray-300 rounded focus:ring-mobiz-primary-color"
                              />
                              <span class="ml-3 text-sm text-gray-700">
                                {{ staff.name }} {{ staff.surname }} ({{ staff.post }})
                              </span>
                            </label>
                          </div>
                          <div
                            v-if="!hasRequiredRoles && currentRoleIndex === 3 && !isSoloStaff"
                            class="p-3 bg-yellow-50 border border-yellow-200 rounded-lg mt-3 text-sm text-yellow-800"
                          >
                            <span class="font-medium">Внимание:</span> Ответственный за обработку должен быть включен в комиссию.
                          </div>
                        </div>
                      </div>

                      <!-- Кнопка "Добавить сотрудника" (только если выбран "new") -->
                       <button
                        :v-if="!isSoloStaff || (isSoloStaff && staffList.length === 0)"
                       @click="addStaff"
                        class="w-full p-4 border-2 border-dashed border-gray-300 rounded-lg hover:border-mobiz-primary-color hover:bg-mobiz-primary-color/5 transition-all duration-200 flex items-center justify-center gap-3"
                      >
                        <svg
                          class="w-5 h-5 text-gray-400"
                          fill="none"
                          stroke="currentColor"
                          viewBox="0 0 24 24"
                        >
                          <path
                            stroke-linecap="round"
                            stroke-linejoin="round"
                            stroke-width="2"
                            d="M12 4v16m8-8H4"
                          />
                        </svg>
                        <span class="text-sm font-semibold text-gray-600"
                          >Добавить сотрудника</span
                        >
                      </button>

                      <!-- Навигация по ролям -->
                      <div class="flex flex-col gap-3 mt-6">
                        <button
                          v-if="currentRoleIndex > 0"
                          @click="prevRole"
                          class="w-full py-3 text-gray-600 rounded-lg border border-gray-200 hover:bg-gray-50 transition-colors text-sm font-semibold"
                        >
                          Назад
                        </button>
                        <button
                          v-if="currentRoleIndex < roleSteps.length - 1"
                          @click="nextRole"
                          :disabled="!isCurrentRoleFilled"
                          class="w-full py-3 bg-mobiz-primary-color text-white rounded-lg hover:bg-mobiz-primary-color-80 disabled:opacity-50 disabled:cursor-not-allowed transition-colors text-sm font-semibold"
                        >
                          Заполнить следующую роль
                        </button>
                        <button
                          v-else
                          @click="handleFinishRoles"
                          :disabled="!isCurrentRoleFilled || (!isSoloStaff && currentRoleIndex === 3 && !hasRequiredRoles)"
                          class="w-full py-3 bg-mobiz-primary-color text-white rounded-lg hover:bg-mobiz-primary-color-80 disabled:opacity-50 disabled:cursor-not-allowed transition-colors text-sm font-semibold"
                        >
                          Завершить настройку
                        </button>
                      </div>
                    </div>

                    <div v-else-if="currentStep === 3" class="space-y-6">
                      <div>
                        <h3 class="text-xl font-semibold text-gray-900">
                          Персональные данные
                        </h3>
                        <p class="text-sm text-gray-500 mt-2">
                          Укажите цели обработки персональных данных, категории
                          субъектов и персональные данные
                        </p>
                      </div>
                      <div
                        v-if="errorMessage"
                        class="bg-red-50 text-red-700 p-4 rounded-lg text-sm"
                      >
                        {{ errorMessage }}
                      </div>
                      <div class="bg-white">
                        <span class="text-sm font-semibold text-gray-700"
                          >Цель {{ currentPdnIndex + 1 }} из
                          {{ pdnList.length || 1 }}</span
                        >
                      </div>
                      <div class="border border-gray-200 rounded-lg p-4 bg-white">
                        <h4 class="font-semibold text-gray-900 mb-4">
                          Цель обработки {{ currentPdnIndex + 1 }}
                        </h4>
                        <div class="mb-4">
                          <label
                            class="block text-sm font-semibold text-gray-700 mb-1"
                            >Цель обработки</label
                          >
                          <input
                            v-model="currentPdn.target"
                            type="text"
                            class="w-full p-3 border border-gray-300 rounded-lg focus:border-mobiz-primary-color focus:ring-1 focus:ring-mobiz-primary-color transition-all duration-200 bg-white text-sm"
                            placeholder="Введите цель обработки"
                            @input="updatePdnAnswer"
                          />
                          <p class="mt-2 text-sm text-gray-500">
                            Укажите с какой целью вы обрабатываете персональные
                            данные. Например: Для работы системы лояльности, Для
                            ведения воинского учета и т.д. Указывается одна цель.
                          </p>
                        </div>
                        <div class="mb-4">
                          <label
                            class="block text-sm font-semibold text-gray-700 mb-1"
                            >Категории субъектов</label
                          >
                          <div class="flex gap-3">
                            <input
                              v-model="currentPdn.categories_subjects_input"
                              type="text"
                              class="flex-1 p-3 border border-gray-300 rounded-lg focus:border-mobiz-primary-color focus:ring-1 focus:ring-mobiz-primary-color transition-all duration-200 bg-white text-sm"
                              placeholder="Введите категорию субъектов"
                              @keyup.enter="addPdnListItem('categories_subjects')"
                            />
                            <button
                              @click="addPdnListItem('categories_subjects')"
                              class="px-4 py-2 bg-mobiz-primary-color text-white rounded-lg hover:bg-mobiz-primary-color-80 disabled:opacity-50 text-sm font-semibold transition-colors duration-200"
                              :disabled="!currentPdn.categories_subjects_input.trim()"
                            >
                              Добавить
                            </button>
                          </div>
                          <p class="mt-2 text-sm text-gray-500">
                            Укажите чьи данные обрабатываете. Например: Клиенты,
                            сотрудники.
                          </p>
                          <div
                            v-if="currentPdn.categories_subjects.length"
                            class="mt-3 space-y-2"
                          >
                            <div
                              v-for="(
                                category, index
                              ) in currentPdn.categories_subjects"
                              :key="index"
                              class="flex justify-between items-center p-3 bg-gray-50 rounded-lg text-sm"
                            >
                              <span class="text-gray-700">{{ category }}</span>
                              <button
                                @click="
                                  removePdnListItem('categories_subjects', index)
                                "
                                class="text-red-500 hover:text-red-700 text-sm font-medium"
                              >
                                Удалить
                              </button>
                            </div>
                          </div>
                        </div>
                        <div class="mb-4">
                          <label
                            class="block text-sm font-semibold text-gray-700 mb-1"
                            >Категории персональных данных</label
                          >
                          <select
                            v-model="currentPdn.categories_pdn_input"
                            class="w-full p-3 border border-gray-300 rounded-lg focus:border-mobiz-primary-color focus:ring-1 focus:ring-mobiz-primary-color transition-all duration-200 bg-white text-sm"
                            @change="addPdnListItem('categories_pdn')"
                          >
                            <option value="" disabled>Выберите категорию</option>
                            <option
                              v-for="category in pdnCategories"
                              :value="category"
                            >
                              {{ category }}
                            </option>
                          </select>
                          <div
                            v-if="currentPdn.categories_pdn.length"
                            class="mt-3 space-y-2"
                          >
                            <div
                              v-for="(category, index) in currentPdn.categories_pdn"
                              :key="index"
                              class="flex justify-between items-center p-3 bg-gray-50 rounded-lg text-sm"
                            >
                              <span class="text-gray-700">{{ category }}</span>
                              <button
                                @click="removePdnListItem('categories_pdn', index)"
                                class="text-red-500 hover:text-red-700 text-sm font-medium"
                              >
                                Удалить
                              </button>
                            </div>
                          </div>
                        </div>
                        <div class="mb-4">
                          <label
                            class="block text-sm font-semibold text-gray-700 mb-1"
                            >Способы обработки персональных данных</label
                          >
                          <div class="flex gap-3">
                            <input
                              v-model="currentPdn.processing_methods_input"
                              type="text"
                              class="flex-1 p-3 border border-gray-300 rounded-lg focus:border-mobiz-primary-color focus:ring-1 focus:ring-mobiz-primary-color transition-all duration-200 bg-white text-sm"
                              placeholder="Введите способ обработки"
                              @keyup.enter="addPdnListItem('processing_methods')"
                            />
                            <button
                              @click="addPdnListItem('processing_methods')"
                              class="px-4 py-2 bg-mobiz-primary-color text-white rounded-lg hover:bg-mobiz-primary-color-80 disabled:opacity-50 text-sm font-semibold transition-colors duration-200"
                              :disabled="!currentPdn.processing_methods_input.trim()"
                            >
                              Добавить
                            </button>
                          </div>
                          <p class="mt-2 text-sm text-gray-500">
                            Укажите все способы обработки персональных данных для этой цели. Примеры: смешанная, с передачей по внутренней сети юридического лица, с передачей по сети Интернет.
                          </p>
                          <div
                            v-if="currentPdn.processing_methods.length"
                            class="mt-3 space-y-2"
                          >
                            <div
                              v-for="(item, index) in currentPdn.processing_methods"
                              :key="index"
                              class="flex justify-between items-center p-3 bg-gray-50 rounded-lg text-sm"
                            >
                              <span class="text-gray-700">{{ item }}</span>
                              <button
                                @click="removePdnListItem('processing_methods', index)"
                                class="text-red-500 hover:text-red-700 text-sm font-medium"
                              >
                                Удалить
                              </button>
                            </div>
                          </div>
                        </div>
                        <div class="mb-4">
                          <label
                            class="block text-sm font-semibold text-gray-700 mb-1"
                            >Действия над персональными данными</label
                          >
                          <div class="flex gap-3">
                            <input
                              v-model="currentPdn.list_actions_input"
                              type="text"
                              class="flex-1 p-3 border border-gray-300 rounded-lg focus:border-mobiz-primary-color focus:ring-1 focus:ring-mobiz-primary-color transition-all duration-200 bg-white text-sm"
                              placeholder="Введите действие"
                              @keyup.enter="addPdnListItem('list_actions')"
                            />
                            <button
                              @click="addPdnListItem('list_actions')"
                              class="px-4 py-2 bg-mobiz-primary-color text-white rounded-lg hover:bg-mobiz-primary-color-80 disabled:opacity-50 text-sm font-semibold transition-colors duration-200"
                              :disabled="!currentPdn.list_actions_input.trim()"
                            >
                              Добавить
                            </button>
                          </div>
                          <p class="mt-2 text-sm text-gray-500">
                            Укажите все действия над персональными данными для этой цели. Примеры: сбор, запись, систематизация, накопление, хранение, уточнение (обновление, изменение), извлечение, использование, передача (предоставление, доступ), блокирование, удаление, уничтожение.
                          </p>
                          <div
                            v-if="currentPdn.list_actions.length"
                            class="mt-3 space-y-2"
                          >
                            <div
                              v-for="(item, index) in currentPdn.list_actions"
                              :key="index"
                              class="flex justify-between items-center p-3 bg-gray-50 rounded-lg text-sm"
                            >
                              <span class="text-gray-700">{{ item }}</span>
                              <button
                                @click="removePdnListItem('list_actions', index)"
                                class="text-red-500 hover:text-red-700 text-sm font-medium"
                              >
                                Удалить
                              </button>
                            </div>
                          </div>
                        </div>
                        <div class="mb-4">
                          <label
                            class="block text-sm font-semibold text-gray-700 mb-1"
                            >Правовые обоснования обработки</label
                          >
                          <div class="flex gap-3">
                            <input
                              v-model="currentPdn.legal_basis_input"
                              type="text"
                              class="flex-1 p-3 border border-gray-300 rounded-lg focus:border-mobiz-primary-color focus:ring-1 focus:ring-mobiz-primary-color transition-all duration-200 bg-white text-sm"
                              placeholder="Введите правовое обоснование"
                              @keyup.enter="addPdnListItem('legal_basis')"
                            />
                            <button
                              @click="addPdnListItem('legal_basis')"
                              class="px-4 py-2 bg-mobiz-primary-color text-white rounded-lg hover:bg-mobiz-primary-color-80 disabled:opacity-50 text-sm font-semibold transition-colors duration-200"
                              :disabled="!currentPdn.legal_basis_input.trim()"
                            >
                              Добавить
                            </button>
                          </div>
                          <p class="mt-2 text-sm text-gray-500">
                            Укажите все правовые обоснования обработки персональных данных для этой цели. Примеры: обработка персональных данных осуществляется с согласия субъекта персональных данных на обработку его персональных данных, обработка персональных данных необходима для достижения целей, предусмотренных международным договором Российской Федерации или законом, для осуществления и выполнения возложенных законодательством Российской Федерации на оператора функций, полномочий и обязанностей.
                          </p>
                          <div
                            v-if="currentPdn.legal_basis.length"
                            class="mt-3 space-y-2"
                          >
                            <div
                              v-for="(item, index) in currentPdn.legal_basis"
                              :key="index"
                              class="flex justify-between items-center p-3 bg-gray-50 rounded-lg text-sm"
                            >
                              <span class="text-gray-700">{{ item }}</span>
                              <button
                                @click="removePdnListItem('legal_basis', index)"
                                class="text-red-500 hover:text-red-700 text-sm font-medium"
                              >
                                Удалить
                              </button>
                            </div>
                          </div>
                        </div>
                      </div>
                      <button
                        @click="addPdn"
                        :disabled="!isCurrentPdnFilled"
                        class="w-full p-4 border-2 border-dashed border-gray-300 rounded-lg hover:border-mobiz-primary-color hover:bg-mobiz-primary-color/5 transition-all duration-200 flex items-center justify-center gap-3 disabled:opacity-50 disabled:cursor-not-allowed"
                      >
                        <svg
                          class="w-5 h-5 text-gray-400"
                          fill="none"
                          stroke="currentColor"
                          viewBox="0 0 24 24"
                        >
                          <path
                            stroke-linecap="round"
                            stroke-linejoin="round"
                            stroke-width="2"
                            d="M12 4v16m8-8H4"
                          />
                        </svg>
                        <span class="text-sm font-semibold text-gray-600"
                          >Добавить цель обработки</span
                        >
                      </button>
                      <div class="flex flex-col gap-3 mt-6">
                        <button
                          @click="prevPdn"
                          class="w-full py-3 text-gray-600 rounded-lg border border-gray-200 hover:bg-gray-50 active:bg-gray-100 transition-colors duration-200 text-sm font-semibold"
                        >
                          Назад
                        </button>
                        <button
                          @click="nextPdn"
                          :disabled="!isCurrentPdnFilled"
                          class="w-full py-3 bg-mobiz-primary-color text-white rounded-lg hover:bg-mobiz-primary-color-80 active:bg-mobiz-primary-color-90 text-sm font-semibold disabled:opacity-50 disabled:cursor-not-allowed transition-colors duration-200"
                        >
                          {{
                            currentPdnIndex < pdnList.length - 1
                              ? "Следующая цель"
                              : "Завершить настройку"
                          }}
                        </button>
                      </div>
                    </div>

                    <div v-else-if="currentStep === 5" class="space-y-6">
  <div>
    <h3 class="text-xl font-semibold text-gray-900">Центры обработки данных (ЦОД)</h3>
    <p class="text-sm text-gray-500 mt-2">
      Укажите информацию о базах данных, содержащих персональные данные граждан РФ
    </p>
  </div>

  <!-- Прогресс-бар -->
  <div class="bg-white rounded-lg p-4 border border-gray-200">
    <div class="flex justify-between text-sm mb-2">
      <span class="font-semibold text-gray-700">
        ЦОД {{ currentAdditionalCodIndex + 1 }} из {{ additionalCodInstances.length || 1 }}
      </span>
      <span class="font-semibold text-mobiz-primary-color">
        {{ Math.round(((currentAdditionalCodIndex + 1) / (additionalCodInstances.length || 1)) * 100) }}%
      </span>
    </div>
    <div class="w-full bg-gray-100 rounded-full h-2 overflow-hidden">
      <div
        class="bg-mobiz-primary-color h-2 rounded-full transition-all duration-300"
        :style="{ width: `${((currentAdditionalCodIndex + 1) / (additionalCodInstances.length || 1)) * 100}%` }"
      ></div>
    </div>
  </div>

  <!-- Список ЦОД -->
  <div v-if="additionalCodInstances.length > 1" class="mb-4">
    <label class="block text-sm font-semibold text-gray-700 mb-2">Выберите ЦОД</label>
    <div class="space-y-2">
      <div
        v-for="(inst, index) in additionalCodInstances"
        :key="index"
        class="flex items-center gap-2"
      >
        <button
          @click="selectCodInstance(index)"
          class="flex-1 p-3 text-left bg-white border rounded-lg hover:bg-gray-50 transition-colors text-sm text-gray-700 truncate"
          :class="{ 'ring-2 ring-mobiz-primary-color border-mobiz-primary-color': currentAdditionalCodIndex === index }"
        >
          ЦОД {{ index + 1 }} — {{ inst.questions.find(q => q.key_question === 'cod_country')?.user_answer || 'Не указано' }}
        </button>
        <button
          v-if="additionalCodInstances.length > 1"
          @click="removeAdditionalCodInstance(index)"
          class="p-2 text-red-500 hover:bg-red-50 rounded-lg transition-colors"
          title="Удалить ЦОД"
        >
          <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
    </div>
  </div>

  <!-- Форма текущего ЦОД -->
  <div class="border border-gray-200 rounded-lg p-4 bg-white">
    <div class="space-y-4">
      <div
        v-for="question in additionalCodInstances[currentAdditionalCodIndex]?.questions || []"
        :key="question.id"
        class="border-b border-gray-200 pb-4 last:border-b-0"
      >
        <h4 class="text-sm font-semibold text-gray-900 mb-2">{{ question.question }}</h4>
        <p v-if="question.description" class="text-xs text-gray-500 mb-2">{{ question.description }}</p>

        <!-- str -->
        <input
          v-if="!question.is_locked && question.type_answer === 'str'"
          v-model="question.user_answer"
          type="text"
          class="w-full p-3 border border-gray-300 rounded-lg focus:border-mobiz-primary-color focus:ring-1 focus:ring-mobiz-primary-color transition-colors text-sm bg-white"
          :placeholder="question.examples?.[0] || 'Введите значение'"
          @input="saveAnswerForAdditionalCod(question)"
        />

        <!-- bool -->
        <div v-else-if="!question.is_locked && question.type_answer === 'bool'" class="flex gap-3">
          <label class="flex-1 flex items-center cursor-pointer p-3 rounded-lg hover:bg-gray-50 transition-colors">
            <input
              type="radio"
              :value="true"
              v-model="question.user_answer"
              @change="saveAnswerForAdditionalCod(question)"
              class="w-4 h-4 text-mobiz-primary-color border-gray-300 focus:ring-mobiz-primary-color"
            />
            <span class="ml-3 text-sm text-gray-700">Да</span>
          </label>
          <label class="flex-1 flex items-center cursor-pointer p-3 rounded-lg hover:bg-gray-50 transition-colors">
            <input
              type="radio"
              :value="false"
              v-model="question.user_answer"
              @change="saveAnswerForAdditionalCod(question)"
              class="w-4 h-4 text-mobiz-primary-color border-gray-300 focus:ring-mobiz-primary-color"
            />
            <span class="ml-3 text-sm text-gray-700">Нет</span>
          </label>
        </div>

        <!-- locked -->
        <div v-else-if="question.is_locked" class="bg-gray-50 p-3 rounded-lg text-sm text-gray-600">
          {{ question.user_answer || 'Не указано' }}
        </div>
      </div>
    </div>
  </div>

  <!-- Кнопка добавления нового ЦОД -->
  <button
    @click="addAdditionalCodInstance"
    class="w-full p-4 border-2 border-dashed border-gray-300 rounded-lg hover:border-mobiz-primary-color hover:bg-mobiz-primary-color/5 transition-all duration-200 flex items-center justify-center gap-3"
  >
    <svg class="w-5 h-5 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4" />
    </svg>
    <span class="text-sm font-semibold text-gray-600">Добавить ЦОД</span>
  </button>

  <!-- Навигация -->
  <div class="flex flex-col gap-3 mt-6">
    <button
      v-if="currentAdditionalCodIndex > 0"
      @click="prevAdditionalCod"
      class="w-full py-3 text-gray-600 rounded-lg border border-gray-200 hover:bg-gray-50 transition-colors text-sm font-semibold"
    >
      Назад
    </button>
    <button
      v-if="currentAdditionalCodIndex < additionalCodInstances.length - 1"
      @click="nextAdditionalCod"
      :disabled="!isCurrentCodFilled"
      class="w-full py-3 bg-mobiz-primary-color text-white rounded-lg hover:bg-mobiz-primary-color-80 disabled:opacity-50 disabled:cursor-not-allowed transition-colors text-sm font-semibold"
    >
      Следующий ЦОД
    </button>
    <button
      v-else
      @click="nextQuestion"
      :disabled="!isCurrentCodFilled"
      class="w-full py-3 bg-mobiz-primary-color text-white rounded-lg hover:bg-mobiz-primary-color-80 disabled:opacity-50 disabled:cursor-not-allowed transition-colors text-sm font-semibold"
    >
      Завершить
    </button>
  </div>
</div>

                    <!-- Navigation -->
                    <div v-if="currentStep !== 2 && currentStep !== 3" class="flex justify-between items-center mt-8">
                      <button
                        v-if="currentQuestionIndex > 0"
                        @click="prevQuestion"
                        class="px-5 py-3 text-gray-600 hover:text-gray-800 rounded-lg border border-gray-200 hover:bg-gray-50 text-sm font-semibold transition-colors duration-200"
                      >
                        Назад
                      </button>
                      <button
                        v-if="currentQuestionIndex < totalQuestionsCount - 1"
                        @click="nextQuestion"
                        :disabled="!isCurrentQuestionAnswered"
                        class="px-5 py-3 bg-mobiz-primary-color text-white rounded-lg hover:bg-mobiz-primary-color-80 text-sm font-semibold disabled:opacity-50 disabled:cursor-not-allowed transition-colors duration-200"
                      >
                        Далее
                      </button>
                      <button
                        v-else
                        @click="generateDocuments"
                        :disabled="!canGenerateDocuments"
                        class="px-5 py-3 bg-mobiz-primary-color text-white rounded-lg hover:bg-mobiz-primary-color-80 text-sm font-semibold disabled:opacity-50 disabled:cursor-not-allowed flex items-center gap-3 transition-colors duration-200"
                      >
                        <svg
                          v-if="generatingDocs"
                          class="animate-spin w-5 h-5"
                          fill="none"
                          viewBox="0 0 24 24"
                        >
                          <circle
                            class="opacity-25"
                            cx="12"
                            cy="12"
                            r="10"
                            stroke="currentColor"
                            stroke-width="4"
                          ></circle>
                          <path
                            class="opacity-75"
                            fill="currentColor"
                            d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"
                          ></path>
                        </svg>
                        <span>{{ generatingDocs ? "Генерация..." : "Создать" }}</span>
                      </button>
                    </div>
                  </div>
                </div>

                <!-- Right -->
                <div
                  v-if="currentStep === 2"
                  class="hidden lg:block w-80 bg-white rounded-2xl p-6 max-h-[90vh] overflow-y-auto shadow-xl popup-animate"
                  style="scrollbar-width: none; -ms-overflow-style: none"
                >
                  <h3 class="text-xl font-semibold text-gray-900 mb-6">
                    Список сотрудников
                  </h3>
                  <div class="space-y-3">
                    <div
                      v-for="(staff, index) in staffList"
                      :key="index"
                      class="flex justify-between items-center p-1 rounded-lg text-sm"
                    >
                      <div class="text-gray-700">
                        <div>{{ staff.name }} {{ staff.surname }}</div>
                        <div v-if="staff.role && staff.role.length > 0" class="text-gray-500 text-xs">
                          роль: {{ staff.role.join(", ") }}
                        </div>
                        <div class="text-gray-500 text-xs">
                          должность: {{ staff.post }}
                        </div>
                      </div>
                      <!-- <button
                        @click="removeStaff(index)"
                        class="text-red-500 hover:text-red-700 transition-colors duration-200"
                      >
                        <svg
                          class="w-5 h-5"
                          fill="none"
                          stroke="currentColor"
                          viewBox="0 24"
                        >
                          <path
                            stroke-linecap="round"
                            stroke-linejoin="round"
                            stroke-width="2"
                            d="M6 18L18 6M6 6l12 12"
                          />
                        </svg>
                      </button> -->
                    </div>
                    <div
                      v-if="staffList.length === 0"
                      class="text-sm text-gray-500 text-center"
                    >
                      Сотрудники не добавлены
                    </div>
                  </div>
                  <button
                  v-if="staffList.length > 0"
                          @click="resetStaff"
                          class="px-4 py-2 mt-2 text-sm font-medium text-red-600 bg-red-50 rounded-lg hover:bg-red-100 transition-colors duration-200"
                        >
                          Сбросить
                        </button>
                </div>
                <div
                  v-else
                  class="hidden lg:block w-80 bg-transparent rounded-2xl p-6 max-h-[90vh] overflow-y-auto"
                  style="scrollbar-width: none; -ms-overflow-style: none"
                ></div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <div v-else-if="isCompleted" class="text-center">
        <div class="rounded-xl p-6 shadow-md bg-white border border-gray-100 h-auto lg:h-48 flex flex-col justify-center">
            <div class="flex flex-col md:flex-row gap-6 items-center">
              <div class="flex-1 text-center md:text-left">
                <h3 class="text-lg sm:text-xl font-medium mb-2">
                  Документы успешно сгенерированы!
                </h3>
                <p class="text-gray-600 mb-4 text-sm">
                  Ваши документы готовы для скачивания.
                </p>
                <div
                  v-if="errorMessage"
                  class="mb-4 p-3 bg-red-50 rounded-lg text-sm border border-red-100"
                >
                  <div class="text-red-600 whitespace-pre-line text-sm">
                    {{ errorMessage }}
                  </div>
                </div>
              </div>

            <!-- Кнопки -->
            <div class="flex flex-col space-y-3 w-full md:w-auto min-w-[200px]">
              <button
                @click="downloadDocuments"
                :disabled="downloadingDocs"
                class="px-4 py-2.5 bg-[#0D725A] hover:bg-[#0a5a48] text-white rounded-lg transition-all disabled:opacity-50 disabled:cursor-not-allowed text-sm font-medium flex items-center justify-center"
              >
                <svg
                  v-if="downloadingDocs"
                  class="animate-spin -ml-1 mr-2 h-4 w-4 text-white"
                  xmlns="http://www.w3.org/2000/svg"
                  fill="none"
                  viewBox="0 0 24 24"
                >
                  <circle
                    class="opacity-25"
                    cx="12"
                    cy="12"
                    r="10"
                    stroke="currentColor"
                    stroke-width="4"
                  ></circle>
                  <path
                    class="opacity-75"
                    fill="currentColor"
                    d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"
                  ></path>
                </svg>
                <svg
                  v-else
                  class="w-4 h-4 mr-2"
                  fill="none"
                  stroke="currentColor"
                  viewBox="0 0 24 24"
                  xmlns="http://www.w3.org/2000/svg"
                >
                  <path
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    stroke-width="2"
                    d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"
                  ></path>
                </svg>
                {{ downloadingDocs ? "Скачивание..." : "Скачать документы" }}
              </button>
              <button
                @click="downloadNotification"
                :disabled="downloadingNotification"
                class="px-4 py-2.5 bg-[#0D725A] hover:bg-[#0a5a48] text-white rounded-lg transition-all disabled:opacity-50 disabled:cursor-not-allowed text-sm font-medium flex items-center justify-center"
              >
                <svg
                  v-if="downloadingNotification"
                  class="animate-spin -ml-1 mr-2 h-4 w-4 text-white"
                  xmlns="http://www.w3.org/2000/svg"
                  fill="none"
                  viewBox="0 0 24 24"
                >
                  <circle
                    class="opacity-25"
                    cx="12"
                    cy="12"
                    r="10"
                    stroke="currentColor"
                    stroke-width="4"
                  ></circle>
                  <path
                    class="opacity-75"
                    fill="currentColor"
                    d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"
                  ></path>
                </svg>
                <svg
                  v-else
                  class="w-4 h-4 mr-2"
                  fill="none"
                  stroke="currentColor"
                  viewBox="0 0 24 24"
                  xmlns="http://www.w3.org/2000/svg"
                >
                  <path
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    stroke-width="2"
                    d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"
                  ></path>
                </svg>
                {{ downloadingNotification ? "Скачивание..." : "Скачать уведомление" }}
              </button>
              <button
                @click="restartForm"
                class="px-4 py-2.5 border border-gray-300 text-gray-700 rounded-lg hover:bg-gray-50 active:bg-gray-100 transition-colors text-sm font-medium"
              >
                Заполнить заново
              </button>
            </div>
          </div>
        </div>
      </div>

    </template>


    <ConfirmAssignModal
      v-model="isAssignOpen"
      :title="assignTitle"
      :message="assignMessage"
      :confirm-text="assignButton"
      :confirming="assigning"
      :confirm-loading-text="assignLoadingText"
      @confirm="confirmAssignFromCard"
    />
  </div>
</template>

<script setup>
import { ref, computed, onMounted, watch, nextTick } from "vue";
import { useRoute } from "vue-router"; 
import companyService from "~/services/company/companyService"; 
import { useUserProfileDemoStore } from "~/store/userProfileDemo";
import { useCompaniesStore } from "~/store/companies";
import ConfirmAssignModal from "~/components/profile/ConfirmAssignModal.vue";

const props = defineProps({
  company: { type: Object, required: true },
  companyFull: { type: Object, required: true },
});

const route = useRoute();
const companyId = computed(() => route.params.id); 

const userProfileStore = useUserProfileDemoStore();
const companiesStore = useCompaniesStore();

const questionnaireData = ref(props.company);

const emit = defineEmits(["update:questionnaire", "upgrade-subscription"]); 

const isStarted = ref(false);
const isCompleted = ref(false);
const loading = ref(false);
const generatingDocs = ref(false);
const downloadingDocs = ref(false);
const downloadingNotification = ref(false);
const errorMessage = ref("");
const questionsData = ref([]);
const staffList = ref([]);
const currentQuestionIndex = ref(0);
const showQuestionPopup = ref(false);
const currentRoleIndex = ref(0);
const selectedStaff = ref("new");
const newStaff = ref({
  name: "",
  surname: "",
  patronymic: "",
  post: "",
});
const currentCod = reactive({
  cod_country: '',
  cod_address: '',
  cod_owner: null,
});
const commissionMembers = ref([]);

const currentPdnIndex = ref(0);
const pdnList = ref([]);
const currentPdn = ref({
  target: "",
  categories_subjects: [],
  categories_subjects_input: "",
  categories_pdn: [],
  categories_pdn_input: "",
  processing_methods: [],
  processing_methods_input: "",
  list_actions: [],
  list_actions_input: "",
  legal_basis: [],
  legal_basis_input: "",
});


const currentAdditionalPdnIndex = ref(0);
const additionalPdnInstances = ref([]); 
const currentAdditionalCodIndex = ref(0);
const additionalCodInstances = ref([]); 

const pdnQuestions = ref([]);
const staffQuestions = ref([]);
const additionalPdnQuestionsTemplate = ref([]); 
const additionalCodQuestionsTemplate = ref([]); 

const pdnCategories = [
  "фамилия", "имя", "отчество", "год рождения", "месяц рождения", "дата рождения",
  "место рождения", "семейное положение", "социальное положение", "имущественное положение",
  "доходы", "пол", "адрес электронной почты", "адрес места жительства", "адрес регистрации",
  "номер телефона", "снилс", "инн", "гражданство", "данные документа, удостоверяющего личность",
  "данные водительского удостоверения", "данные документа, удостоверяющего личность за пределами Российской Федерации",
  "реквизиты банковской карты", "содержащиеся в свидетельстве о рождении",
];

const roleSteps = computed(() => {
  if (isSoloStaff.value) {
    return [
      { title: "Руководитель", role: "Руководитель", required: true }
    ];
  } else {
    return [
      { title: "Руководитель", role: "Руководитель", required: true },
      {
        title: "Ответственный за обработку персональных данных",
        role: "Ответственный за обработку персональных данных",
        required: true,
      },
      {
        title: "Администратор информационной безопасности",
        role: "Администратор информационной безопасности",
        required: true,
      },
      { title: "Члены комиссии", role: "Член комиссии", required: false },
    ];
  }
});

const resetStaff = () => {
  if (!confirm('Вы уверены, что хотите сбросить всех сотрудников? Это действие нельзя отменить.')) {
    return;
  }

  staffList.value = [];
  commissionMembers.value = [];
  selectedStaff.value = 'new';
  currentRoleIndex.value = 0;
  newStaff.value = { name: '', surname: '', patronymic: '', post: '' };
  errorMessage.value = '';

  updateStaffAnswer();
};

const isSoloStaff = computed(() => selectedQuestionnaireId.value === 3);

const availableRoles = ref([
  { value: "Руководитель", label: "Руководитель" },
  {
    value: "Ответственный за обработку персональных данных",
    label: "Ответственный за обработку персональных данных",
  },
  {
    value: "Администратор информационной безопасности",
    label: "Администратор информационной безопасности",
  },
  { value: "Член комиссии", label: "Член комиссии" },
  { value: "Пользователь", label: "Пользователь" },
]);

const paymentModal = ref(null);
const isAssignOpen = ref(false);
const assigning = ref(false);
const pendingCompany = ref(null);
const assignTitle = "Подтверждение";
const assignButton = "Поместить";
const assignLoadingText = "Выполняется...";
const assignMessage = computed(() => {
  if (!pendingCompany.value) return "";
  return `Вы уверены, что хотите поместить компанию ${
    pendingCompany.value.info?.name || pendingCompany.value.name
  } в пустой слот? Действие необратимо.`;
});

const hasSubscription = computed(() => {
  return (
    userProfileStore.userData?.subscription &&
    userProfileStore.userData?.subscription?.name !== "Free"
  );
});

const isCompanyInProSlot = computed(() => {
  if (!currentCompany.value) return false;
  const proCompanyIds = userProfileStore.userData?.companies?.companies || [];
  return proCompanyIds.includes(currentCompany.value.id);
});

const currentCompany = computed(() => {
  const companyId = route.params.id;
  return companiesData.value.find((c) => c.id === parseInt(companyId));
});

const companiesData = computed(() => {
  const ud = userProfileStore.userData?.companies?.companies_data;
  if (Array.isArray(ud) && ud.length) return ud;
  return Array.isArray(companiesStore.companies)
    ? companiesStore.companies
    : [];
});

const isSubscriptionValid = computed(() => {
  return hasSubscription.value && isCompanyInProSlot.value;
});

const questionnaires = ref([]);

const selectedQuestionnaireId = ref(null);
const selectedQuestionnaire = ref(null);
const isSelecting = ref(false);
const hasStaff = ref(true);
const companyType = ref(null);
const showStaffPrompt = ref(false);

const companyInn = ref("");

const hasSavedProgress = computed(() => {
  try {
    const savedStateStr = localStorage.getItem(`rkn-docs_state_${companyInn.value}`);
    if (!savedStateStr) return false;
    const parsed = JSON.parse(savedStateStr);
    return parsed.isStarted === true && !isCompleted.value;
  } catch {
    return false;
  }
});

const currentName = computed({
  get() {
    if (selectedStaff.value === 'new') {
      return newStaff.value.name || '';
    }
    const idx = selectedStaff.value;
    if (typeof idx === 'number' && staffList.value[idx]) {
      return staffList.value[idx].name || '';
    }
    return '';
  },
  set(value) {
    if (selectedStaff.value === 'new') {
      newStaff.value.name = value;
    } else if (typeof selectedStaff.value === 'number') {
      const idx = selectedStaff.value;
      if (staffList.value[idx]) {
        staffList.value[idx].name = value;
        updateStaffAnswer();
      }
    }
  }
});

const currentSurname = computed({
  get() {
    if (selectedStaff.value === 'new') {
      return newStaff.value.surname || '';
    }
    const idx = selectedStaff.value;
    if (typeof idx === 'number' && staffList.value[idx]) {
      return staffList.value[idx].surname || '';
    }
    return '';
  },
  set(value) {
    if (selectedStaff.value === 'new') {
      newStaff.value.surname = value;
    } else if (typeof selectedStaff.value === 'number') {
      const idx = selectedStaff.value;
      if (staffList.value[idx]) {
        staffList.value[idx].surname = value;
        updateStaffAnswer();
      }
    }
  }
});

const currentPatronymic = computed({
  get() {
    if (selectedStaff.value === 'new') {
      return newStaff.value.patronymic || '';
    }
    const idx = selectedStaff.value;
    if (typeof idx === 'number' && staffList.value[idx]) {
      return staffList.value[idx].patronymic || '';
    }
    return '';
  },
  set(value) {
    if (selectedStaff.value === 'new') {
      newStaff.value.patronymic = value;
    } else if (typeof selectedStaff.value === 'number') {
      const idx = selectedStaff.value;
      if (staffList.value[idx]) {
        staffList.value[idx].patronymic = value;
        updateStaffAnswer();
      }
    }
  }
});

const currentPost = computed({
  get() {
    if (selectedStaff.value === 'new') {
      return newStaff.value.post || '';
    }
    const idx = selectedStaff.value;
    if (typeof idx === 'number' && staffList.value[idx]) {
      return staffList.value[idx].post || '';
    }
    return '';
  },
  set(value) {
    if (selectedStaff.value === 'new') {
      newStaff.value.post = value;
    } else if (typeof selectedStaff.value === 'number') {
      const idx = selectedStaff.value;
      if (staffList.value[idx]) {
        staffList.value[idx].post = value;
        updateStaffAnswer();
      }
    }
  }
});

// Выбор нового сотрудника
const selectNewStaff = () => {
  selectedStaff.value = 'new';
  currentName.value = '';
  currentSurname.value = '';
  currentPatronymic.value = '';
  currentPost.value = '';
};

// Выбор существующего сотрудника для редактирования
const selectExistingStaff = (index) => {
  selectedStaff.value = index;
  const staff = staffList.value[index];
  currentName.value = staff.name || '';
  currentSurname.value = staff.surname || '';
  currentPatronymic.value = staff.patronymic || '';
  currentPost.value = staff.post || '';
};

// Удаление сотрудника
const removeStaff = (index) => {
  if (!confirm('Удалить этого сотрудника? Это действие нельзя отменить.')) return;

  // Удаляем из списка
  staffList.value.splice(index, 1);

  // Удаляем из комиссии, если был
  commissionMembers.value = commissionMembers.value
    .filter(i => i !== index)
    .map(i => (i > index ? i - 1 : i));

  // Сбрасываем выбор, если удалён текущий
  if (selectedStaff.value === index) {
    selectedStaff.value = 'new';
    currentName.value = '';
    currentSurname.value = '';
    currentPatronymic.value = '';
    currentPost.value = '';
  } else if (selectedStaff.value > index) {
    selectedStaff.value--;
  }

  // Сохраняем изменения
  updateStaffAnswer();
};

const presetSoloStaff = () => {
  if (isSoloStaff.value && props.companyFull && staffList.value.length === 0) {
    
    const fullName = props.companyFull.info?.full_name || props.companyFull.name || '';
    const parts = fullName.trim().split(' ');
    const surname = parts[0] || '';
    const name = parts[1] || '';
    const patronymic = parts[2] || '';
    const post = props.companyFull.info?.post || 'Индивидуальный предприниматель';

    if (surname && name) { 
      const soloRoles = [
        'Руководитель',
        'Ответственный за обработку персональных данных',
        'Администратор информационной безопасности'
      ];

      const presetStaff = {
        name: name.trim(),
        surname: surname.trim(),
        patronymic: patronymic.trim(),
        post: post.trim(),
        role: [...soloRoles]
      };

      staffList.value = [presetStaff];
      selectedStaff.value = 0; 
      updateStaffAnswer(); 
      console.log('Предзаполнен staff для solo ИП:', presetStaff);
    }
  }
};

const resumeQuestionnaire = async () => {
  try {
    const savedStateStr = localStorage.getItem(`rkn-docs_state_${companyInn.value}`);
    if (!savedStateStr) return;
    const parsedState = JSON.parse(savedStateStr);
    const savedId = parsedState.selectedQuestionnaireId;
    if (!savedId) return;

    selectedQuestionnaireId.value = savedId;
    selectedQuestionnaire.value = questionnaires.value.find(q => q.id === savedId);
    if (!selectedQuestionnaire.value) return;

    hasStaff.value = !selectedQuestionnaire.value.title?.includes('без сотрудников');
    if (selectedQuestionnaireId.value === 3) {
      hasStaff.value = true;
    }

    await loadQuestions(savedId);

    const hasGenerated = await checkGeneratedDocs(savedId);
    if (hasGenerated) {
      isCompleted.value = true;
    } else {
      isStarted.value = true;
      loadSavedState();
    }

    isSelecting.value = false;
    showStaffPrompt.value = false;
    showQuestionPopup.value = false;
  } catch (error) {
    console.error('Error resuming questionnaire:', error);
    localStorage.removeItem(`rkn-docs_state_${companyInn.value}`);
    localStorage.removeItem(`rkn-docs_answers_${companyInn.value}`);
    errorMessage.value = 'Ошибка при восстановлении анкеты. Начните заново.';
  }
};

const selectQuestionnaire = async (id) => {
  selectedQuestionnaireId.value = id;
  selectedQuestionnaire.value = questionnaires.value.find(q => q.id === id);
  hasStaff.value = !selectedQuestionnaire.value?.title?.includes('без сотрудников');
  if (selectedQuestionnaireId.value === 3) {
    hasStaff.value = true;
  }
  isSelecting.value = false;
  await loadQuestions(id);
  const hasGenerated = await checkGeneratedDocs(id);
  if (!hasGenerated) {
    showQuestionPopup.value = true;
  }
  saveQuestionnaireState();
};

const resetQuestionnaire = async (qId) => {
  try {
    console.log('Resetting questionnaire locally:', qId);
    
    localStorage.removeItem(`rkn-docs_answers_${companyInn.value}`);
    localStorage.removeItem(`rkn-docs_state_${companyInn.value}`);
    isCompleted.value = false;
    questionsData.value = []; 
    staffList.value = [];
    pdnList.value = [];
    additionalPdnInstances.value = [];
    additionalCodInstances.value = [];
    console.log('Questionnaire reset locally');
  } catch (error) {
    console.error('Error resetting questionnaire locally:', error);
  }
};

const handleIpStaffSelection = async (hasEmployees) => {
  console.log('handleIpStaffSelection called with hasEmployees:', hasEmployees);
  const key = hasEmployees ? "ip_with_employees" : "ip_no_employees";
  const q = questionnaires.value.find(qq => qq.key === key);
  if (!q) {
    console.error('Questionnaire not found for key:', key);
    errorMessage.value = 'Анкета не найдена. Попробуйте снова.';
    return;
  }

  console.log('Selected questionnaire:', q);
  selectedQuestionnaireId.value = q.id;
  selectedQuestionnaire.value = q;
  hasStaff.value = hasEmployees;
  if (q.id === 3) {
    hasStaff.value = true;
  }
  isCompleted.value = false;
  showStaffPrompt.value = false;

  try {
    await loadQuestions(q.id);
    console.log('Questions loaded:', questionsData.value);
    const hasGenerated = await checkGeneratedDocs(q.id);
    console.log('Has generated:', hasGenerated);

    if (hasGenerated) {
      
      const confirmReset = confirm('Документы уже сгенерированы. Хотите начать анкету заново?');
      if (confirmReset) {
        await resetQuestionnaire(q.id);
        await loadQuestions(q.id); 
      }
    }

    
    showQuestionPopup.value = true;

    saveQuestionnaireState();
  } catch (error) {
    console.error('Error in handleIpStaffSelection:', error);
    errorMessage.value = 'Ошибка при загрузке анкеты. Попробуйте снова.';
  }
};

const getOrderedIndices = () => {
  let indices = [0, 1, 4, 5];
  indices.push(3);
  if (hasStaff.value) {
    indices.splice(indices.length - 1, 0, 2);
  }
  return indices;
};

const totalQuestionsCount = computed(() => {
  let count = 0;
  const indices = getOrderedIndices();
  indices.forEach(index => {
    const category = questionsData.value[index];
    if (index === 2 || index === 3) {
      count += 1;
    } else if (index === 4) {
      
      count += additionalPdnInstances.value.length || (category ? 1 : 0); 
    } else if (index === 5) {
      
      count += additionalCodInstances.value.length || (category ? 1 : 0);
    } else {
      count += Math.ceil((category || []).length / 4);
    }
  });
  return count;
});

const progressPercentage = computed(() => {
  if (totalQuestionsCount.value === 0) return 0;
  return Math.round((answeredQuestionsCount.value / totalQuestionsCount.value) * 100);
});

const flattenedQuestions = computed(() => {
  const questions = [];
  const indices = getOrderedIndices();
  let flatIndex = 0; 
  indices.forEach(categoryIndex => {
    const category = questionsData.value[categoryIndex];
    if (categoryIndex === 2 || categoryIndex === 3) {
      questions.push({
        categoryIndex,
        isStaffStep: categoryIndex === 2,
        isPdnStep: categoryIndex === 3,
      });
    } else if (categoryIndex === 4) {
      const instCount = additionalPdnInstances.value.length || (category ? 1 : 0);
      for (let i = 0; i < instCount; i++) {
        const inst = additionalPdnInstances.value[i] || { questions: additionalPdnQuestionsTemplate.value.map(q => ({...q, user_answer: null})) };
        questions.push({
          categoryIndex,
          instanceIndex: i,
          questions: inst.questions,
          isBatch: true,
        });
      }
    } else if (categoryIndex === 5) {
      const instCount = additionalCodInstances.value.length || (category ? 1 : 0);
      for (let i = 0; i < instCount; i++) {
        const inst = additionalCodInstances.value[i] || { questions: additionalCodQuestionsTemplate.value.map(q => ({...q, user_answer: null})) };
        questions.push({
          categoryIndex,
          instanceIndex: i,
          questions: inst.questions,
          isBatch: true,
        });
      }
    } else {
      for (let i = 0; i < category.length; i += 4) {
        questions.push({
          categoryIndex,
          questions: category.slice(i, i + 4),
          isBatch: true,
        });
      }
    }
  });
  return questions;
});

const currentQuestion = computed(() => {
  return flattenedQuestions.value[currentQuestionIndex.value] || null;
});

const currentStep = computed(() => {
  return currentQuestion.value?.categoryIndex || 0;
});

const answeredQuestionsCount = computed(() => {
  let count = 0;
  const indices = getOrderedIndices();
  indices.forEach(index => {
    const category = questionsData.value[index];
    if (index === 2) {
      if (hasRequiredRoles.value) count += 1;
    } else if (index === 3) {
      if (isPdnFilled.value) count += 1;
    } else if (index === 4) {
      count += additionalPdnInstances.value.filter(inst => isAdditionalPdnInstanceAnswered(inst)).length;
    } else if (index === 5) {
      count += additionalCodInstances.value.filter(inst => isAdditionalCodInstanceAnswered(inst)).length;
    } else {
      const answeredInCategory = (category || []).filter((q) =>
        isQuestionAnswered(q)
      ).length;
      count += Math.ceil(answeredInCategory / 4);
    }
  });
  return count;
});

const isCurrentQuestionAnswered = computed(() => {
  if (!currentQuestion.value) return false;

  if (currentQuestion.value.isStaffStep) {
    return hasStaff.value ? hasRequiredRoles.value : true;
  }
  if (currentQuestion.value.isPdnStep) {
    return isPdnFilled.value;
  }

  if (currentQuestion.value.categoryIndex === 4) {
    const instIdx = currentQuestion.value.instanceIndex || 0;
    return isAdditionalPdnInstanceAnswered(additionalPdnInstances.value[instIdx]);
  }
  if (currentQuestion.value.categoryIndex === 5) {
    const instIdx = currentQuestion.value.instanceIndex || 0;
    return isAdditionalCodInstanceAnswered(additionalCodInstances.value[instIdx]);
  }

  return currentQuestion.value.questions.every((q) => isQuestionAnswered(q));
});

const canGenerateDocuments = computed(() => {
  return (
    answeredQuestionsCount.value >= totalQuestionsCount.value &&
    !generatingDocs.value &&
    isSubscriptionValid.value 
  );
});

const currentQuestions = computed(() => {
  if (!currentQuestion.value) return [];

  if (currentQuestion.value.isStaffStep || currentQuestion.value.isPdnStep) {
    return questionsData.value[currentQuestion.value.categoryIndex] || [];
  }

  if (currentQuestion.value.categoryIndex === 4) {
    const instIdx = currentQuestion.value.instanceIndex || 0;
    const inst = additionalPdnInstances.value[instIdx];
    return inst ? inst.questions : additionalPdnQuestionsTemplate.value.map(q => ({...q, user_answer: null}));
  }
  if (currentQuestion.value.categoryIndex === 5) {
    const instIdx = currentQuestion.value.instanceIndex || 0;
    const inst = additionalCodInstances.value[instIdx];
    return inst ? inst.questions : additionalCodQuestionsTemplate.value.map(q => ({...q, user_answer: null}));
  }

  return currentQuestion.value.questions || [];
});

const hasRequiredRoles = computed(() => {
  if (isSoloStaff.value) {
    const roleCounts = {};
    staffList.value.forEach(staff => {
      if (staff.role) {
        staff.role.forEach(r => {
          roleCounts[r] = (roleCounts[r] || 0) + 1;
        });
      }
    });
    return [
      "Руководитель",
      "Ответственный за обработку персональных данных",
      "Администратор информационной безопасности"
    ].every(role => roleCounts[role] === 1);
  } else {
    const roleCounts = {};
    staffList.value.forEach(staff => {
      if (staff.role) {
        staff.role.forEach(r => {
          roleCounts[r] = (roleCounts[r] || 0) + 1;
        });
      }
    });
    const requiredRoles = [
      "Руководитель",
      "Ответственный за обработку персональных данных",
      "Администратор информационной безопасности",
    ];
    const hasExactRoles = requiredRoles.every((role) => roleCounts[role] === 1);
    return hasExactRoles &&
      (currentRoleIndex.value < 3 || commissionMembers.value.length >= 1);
  }
});

const isCurrentRoleFilled = computed(() => {
  if (isSoloStaff.value) {
    if (staffList.value.length > 0) {
      return staffList.value.every(s => s.name?.trim() && s.surname?.trim() && s.post?.trim());
    }
    return false;
  }
  if (selectedStaff.value === "new") {
    return newStaff.value.name?.trim() && newStaff.value.surname?.trim() && newStaff.value.post?.trim();
  } else {
    const idx = selectedStaff.value;
    const staff = staffList.value[idx];
    return staff && staff.name?.trim() && staff.surname?.trim() && staff.post?.trim() &&
           staff.role?.includes(roleSteps.value[currentRoleIndex.value].role);
  }
});

const isPdnFilled = computed(() => {
  return (
    pdnList.value.length > 0 &&
    pdnList.value.every(
      (pdn) =>
        pdn.target?.trim() &&
        pdn.categories_subjects?.length > 0 &&
        pdn.categories_pdn?.length > 0
    )
  );
});

const isCurrentPdnFilled = computed(() => {
  return (
    currentPdn.value.target?.trim() &&
    currentPdn.value.categories_subjects?.length > 0 &&
    currentPdn.value.categories_pdn?.length > 0
  );
});

const isAdditionalPdnInstanceAnswered = (inst) => {
  if (!inst || !inst.questions) return false;
  return inst.questions.every(q => isQuestionAnswered(q));
};

const isAdditionalCodInstanceAnswered = (inst) => {
  if (!inst || !inst.questions) return false;
  return inst.questions.every(q => isQuestionAnswered(q));
};

const prevPdn = () => {
  if (currentPdnIndex.value > 0) {
    updatePdnAnswer();
    currentPdnIndex.value--;
    currentPdn.value = { ...pdnList.value[currentPdnIndex.value], categories_subjects_input: "", categories_pdn_input: "", processing_methods_input: "", list_actions_input: "", legal_basis_input: "" };
    errorMessage.value = "";
  } else {
    prevQuestion();
  }
};

const getCategoryTitle = (categoryIndex) => {
  const titles = [
    "Информация о компании",
    "Дополнительная информация",
    "Сотрудники",
    "Персональные данные",
    "Дополнительные ПДН",
    "Дополнительные COD",
  ];
  return titles[categoryIndex] || `Категория ${categoryIndex + 1}`;
};

const isQuestionAnswered = (question) => {
  if (question.isStaffStep) {
    return hasStaff.value ? hasRequiredRoles.value : true;
  }
  if (question.isPdnStep) {
    return isPdnFilled.value;
  }
  if (question.user_answer === null || question.user_answer === undefined)
    return false;
  if (Array.isArray(question.user_answer))
    return question.user_answer.length > 0;
  if (typeof question.user_answer === "string") {
    if (question.id === 9) {
      return true;
    } else {
      return question.user_answer.trim() !== "";
    }
  }
  return true;
};

const getStaffField = (staff, key) => {
  switch (key) {
    case 'name': return staff.name || '';
    case 'surname': return staff.surname || '';
    case 'patronymic': return staff.patronymic || '';
    case 'post': return staff.post || '';
    case 'role': return Array.isArray(staff.role) ? staff.role : [];
    default: return '';
  }
};

const getPdnField = (pdn, key) => {
  switch (key) {
    case 'target': return pdn.target || '';
    case 'categories_subjects': return Array.isArray(pdn.categories_subjects) ? pdn.categories_subjects : [];
    case 'categories_pdn': return Array.isArray(pdn.categories_pdn) ? pdn.categories_pdn : [];
    case 'processing_methods': return Array.isArray(pdn.processing_methods) ? pdn.processing_methods : [];
    case 'list_actions': return Array.isArray(pdn.list_actions) ? pdn.list_actions : ['сбор', 'запись', 'систематизация', 'накопление', 'хранение', 'уточнение (обновление, изменение)', 'извлечение', 'использование', 'передача (предоставление, доступ)', 'блокирование', 'удаление', 'уничтожение'];
    case 'legal_basis': return Array.isArray(pdn.legal_basis) ? pdn.legal_basis : ['обработка персональных данных осуществляется с согласия субъекта персональных данных на обработку его персональных данных', 'обработка персональных данных необходима для достижения целей, предусмотренных международным договором Российской Федерации или законом, для осуществления и выполнения возложенных законодательством Российской Федерации на оператора функций, полномочий и обязанностей'];
    default: return '';
  }
};

const navigateToStep = (questionIndex) => {
  if (
    questionIndex >= 0 &&
    questionIndex < flattenedQuestions.value.length &&
    questionIndex <= answeredQuestionsCount.value
  ) {
    currentQuestionIndex.value = questionIndex;
    currentRoleIndex.value = 0;
    currentPdnIndex.value = 0;
    currentAdditionalPdnIndex.value = 0;
    currentAdditionalCodIndex.value = 0;
    if (flattenedQuestions.value[questionIndex].isPdnStep) {
      currentPdn.value =
        pdnList.value.length > 0
          ? { ...pdnList.value[0], categories_subjects_input: "", categories_pdn_input: "", processing_methods_input: "", list_actions_input: "", legal_basis_input: "" }
          : {
              target: "",
              categories_subjects: [],
              categories_subjects_input: "",
              categories_pdn: [],
              categories_pdn_input: "",
              processing_methods: [],
              processing_methods_input: "",
              list_actions: [],
              list_actions_input: "",
              legal_basis: [],
              legal_basis_input: "",
            };
    }
    showQuestionPopup.value = false;
    setTimeout(() => {
      showQuestionPopup.value = true;
      saveQuestionnaireState();
    }, 100);
  }
};

const nextRole = () => {
  const role = roleSteps.value[currentRoleIndex.value].role;
  let targetIndex = null;
  if (selectedStaff.value === "new") {
    if (staffList.value.some(s => s.role?.includes(role))) {
      errorMessage.value = `Роль "${role}" уже назначена другому сотруднику.`;
      return;
    }
  } else {
    targetIndex = parseInt(selectedStaff.value);
    if (staffList.value.some((s, i) => i !== targetIndex && s.role?.includes(role))) {
      errorMessage.value = `Роль "${role}" уже назначена другому сотруднику.`;
      return;
    }
  }
  if (!isCurrentRoleFilled.value) {
    errorMessage.value = "Пожалуйста, заполните данные сотрудника.";
    return;
  }
  if (selectedStaff.value === "new") {
    addStaff();
  } else {
    assignRoleToSelectedStaff();
  }
  if (currentRoleIndex.value < roleSteps.value.length - 1) {
    currentRoleIndex.value++;
    selectedStaff.value = "new";
    newStaff.value = { name: "", surname: "", patronymic: "", post: "" };
  }
};

const prevRole = () => {
  if (currentRoleIndex.value > 0) {
    currentRoleIndex.value--;
    selectedStaff.value = "new";
    newStaff.value = { name: "", surname: "", patronymic: "", post: "" }; 
  }
};

const handleFinishRoles = () => {
  if (!isSoloStaff.value && currentRoleIndex.value === 3) {
    if (hasRequiredRoles.value) {
      nextQuestion();
    } else {
      errorMessage.value = "Необходимо выбрать хотя бы одного члена комиссии.";
    }
    return;
  }
  if (selectedStaff.value === "new" && isCurrentRoleFilled.value) {
    addStaff();
  } else if (selectedStaff.value !== "new" && !staffList.value[selectedStaff.value]?.role?.includes(roleSteps.value[currentRoleIndex.value].role)) {
    assignRoleToSelectedStaff();
  }
  if (hasRequiredRoles.value) {
    nextQuestion();
  } else {
    errorMessage.value = "Не все обязательные роли заполнены.";
  }
};

const nextPdn = () => {
  updatePdnAnswer();

  if (!isCurrentPdnFilled.value) {
    errorMessage.value =
      "Пожалуйста, заполните все поля для текущей цели обработки.";
    return;
  }

  if (currentPdnIndex.value < pdnList.value.length - 1) {
    currentPdnIndex.value++;
    currentPdn.value = { ...pdnList.value[currentPdnIndex.value], categories_subjects_input: "", categories_pdn_input: "", processing_methods_input: "", list_actions_input: "", legal_basis_input: "" };
  } else {
    if (isPdnFilled.value) {
      nextQuestion();
    } else {
      errorMessage.value = "Необходимо заполнить все цели обработки.";
    }
  }
};

const addPdn = () => {
  updatePdnAnswer();

  if (!isCurrentPdnFilled.value) {
    errorMessage.value =
      "Пожалуйста, заполните текущую цель перед добавлением новой.";
    return;
  }

  pdnList.value.push({
    target: "",
    categories_subjects: [],
    categories_subjects_input: "",
    categories_pdn: [],
    categories_pdn_input: "",
    processing_methods: [],
    processing_methods_input: "",
    list_actions: [],
    list_actions_input: "",
    legal_basis: [],
    legal_basis_input: "",
  });
  currentPdnIndex.value = pdnList.value.length - 1;
  currentPdn.value = { ...pdnList.value[currentPdnIndex.value] };
};

const capitalizeFirstLetter = (str) => {
  if (!str) return '';
  return str.charAt(0).toUpperCase() + str.slice(1).toLowerCase();
};

const addPdnListItem = (field) => {
  const inputKey = `${field}_input`;
  if (currentPdn.value[inputKey]?.trim()) {
    let inputValue = currentPdn.value[inputKey].trim();
    const capitalizedValue = capitalizeFirstLetter(inputValue);
    if (field === 'categories_pdn' && inputValue.includes(',')) {
      const splitValues = inputValue.split(',').map(v => capitalizeFirstLetter(v.trim())).filter(v => v);
      splitValues.forEach(value => {
        if (!currentPdn.value[field].includes(value)) {
          currentPdn.value[field].push(value);
        }
      });
    } else if (!currentPdn.value[field].includes(capitalizedValue)) {
      currentPdn.value[field].push(capitalizedValue);
    }
    currentPdn.value[inputKey] = "";
    updatePdnAnswer();
  }
};

const removePdnListItem = (field, index) => {
  currentPdn.value[field].splice(index, 1);
  updatePdnAnswer();
};

const updatePdnAnswer = () => {
  pdnList.value[currentPdnIndex.value] = { ...currentPdn.value };
  try {
    const savedData = JSON.parse(
      localStorage.getItem(`rkn-docs_answers_${companyInn.value}`) || "{}"
    );
    savedData.pdn = pdnList.value;
    localStorage.setItem(
      `rkn-docs_answers_${companyInn.value}`,
      JSON.stringify(savedData)
    );
  } catch (error) {
    console.error("Ошибка при сохранении данных ПД:", error);
    errorMessage.value = "Ошибка при сохранении данных ПД.";
  }
};


const addAdditionalPdnInstance = () => {
  const newInst = {
    instanceId: additionalPdnInstances.value.length + 1,
    questions: additionalPdnQuestionsTemplate.value.map(q => ({...q, user_answer: q.preliminary_answer || null}))
  };
  additionalPdnInstances.value.push(newInst);
  currentAdditionalPdnIndex.value = additionalPdnInstances.value.length - 1;
  saveAdditionalPdn();
};

const removeAdditionalPdnInstance = (index) => {
  additionalPdnInstances.value.splice(index, 1);
  if (currentAdditionalPdnIndex.value >= additionalPdnInstances.value.length) {
    currentAdditionalPdnIndex.value = additionalPdnInstances.value.length - 1;
  }
  saveAdditionalPdn();
};

const nextAdditionalPdn = () => {
  if (currentAdditionalPdnIndex.value < additionalPdnInstances.value.length - 1) {
    if (!isAdditionalPdnInstanceAnswered(additionalPdnInstances.value[currentAdditionalPdnIndex.value])) {
      errorMessage.value = "Заполните текущий экземпляр перед переходом.";
      return;
    }
    currentAdditionalPdnIndex.value++;
  } else if (isAdditionalPdnInstanceAnswered(additionalPdnInstances.value[currentAdditionalPdnIndex.value])) {
    nextQuestion();
  } else {
    errorMessage.value = "Заполните текущий экземпляр.";
  }
};

const prevAdditionalPdn = () => {
  if (currentAdditionalPdnIndex.value > 0) {
    currentAdditionalPdnIndex.value--;
  } else {
    prevQuestion();
  }
};

const saveAdditionalPdn = () => {
  try {
    const savedData = JSON.parse(localStorage.getItem(`rkn-docs_answers_${companyInn.value}`) || "{}");
    savedData.additional_pdn = additionalPdnInstances.value.map(inst => inst.questions.map(q => ({id: q.id, key_question: q.key_question, answer: q.user_answer})));
    localStorage.setItem(`rkn-docs_answers_${companyInn.value}`, JSON.stringify(savedData));
  } catch (error) {
    console.error("Ошибка сохранения additional_pdn:", error);
  }
};

const saveAnswerForAdditionalPdn = (question) => {
  
  const inst = additionalPdnInstances.value[currentAdditionalPdnIndex.value];
  if (inst) {
    saveAdditionalPdn();
  }
};


const addAdditionalCodInstance = () => {
  const newInst = {
    instanceId: additionalCodInstances.value.length + 1,
    questions: additionalCodQuestionsTemplate.value.map(q => ({
      ...q,
      user_answer: q.preliminary_answer || null
    }))
  };
  additionalCodInstances.value.push(newInst);
  currentAdditionalCodIndex.value = additionalCodInstances.value.length - 1;
  saveAdditionalCod();
};

const removeAdditionalCodInstance = (index) => {
  additionalCodInstances.value.splice(index, 1);
  if (currentAdditionalCodIndex.value >= additionalCodInstances.value.length) {
    currentAdditionalCodIndex.value = Math.max(0, additionalCodInstances.value.length - 1);
  }
  saveAdditionalCod();
};

const selectCodInstance = (index) => {
  currentAdditionalCodIndex.value = index;
};

const isCurrentCodFilled = computed(() => {
  const inst = additionalCodInstances.value[currentAdditionalCodIndex.value];
  if (!inst) return false;
  return inst.questions.every(q => {
    if (q.is_locked) return true;
    if (q.type_answer === 'bool') return q.user_answer !== null;
    if (q.type_answer === 'list') return Array.isArray(q.user_answer) && q.user_answer.length > 0;
    return q.user_answer && q.user_answer.toString().trim() !== '';
  });
});

const nextAdditionalCod = () => {
  if (currentAdditionalCodIndex.value < additionalCodInstances.value.length - 1) {
    if (!isCurrentCodFilled.value) {
      errorMessage.value = "Заполните текущий ЦОД перед переходом.";
      return;
    }
    currentAdditionalCodIndex.value++;
  } else if (isCurrentCodFilled.value) {
    nextQuestion();
  } else {
    errorMessage.value = "Заполните текущий ЦОД.";
  }
};

const prevAdditionalCod = () => {
  if (currentAdditionalCodIndex.value > 0) {
    currentAdditionalCodIndex.value--;
  } else {
    prevQuestion();
  }
};

const saveAdditionalCod = () => {
  try {
    const savedData = JSON.parse(localStorage.getItem(`rkn-docs_answers_${companyInn.value}`) || "{}");
    savedData.additional_cod = additionalCodInstances.value.map(inst =>
      inst.questions.map(q => ({
        id: q.id,
        key_question: q.key_question,
        answer: q.user_answer
      }))
    );
    localStorage.setItem(`rkn-docs_answers_${companyInn.value}`, JSON.stringify(savedData));
  } catch (error) {
    console.error("Ошибка сохранения additional_cod:", error);
  }
};

const saveAnswerForAdditionalCod = (question) => {
  saveAdditionalCod();
};

const nextQuestion = () => {
  if (currentQuestion.value?.isStaffStep && !hasStaff.value) {
    
    currentQuestionIndex.value++;
    return nextQuestion();
  }

  
  // if (currentStep.value === 4) {
  //   nextAdditionalPdn();
  //   return;
  // }
  // if (currentStep.value === 5) {
  //   nextAdditionalCod();
  //   return;
  // }

  if (currentQuestionIndex.value < flattenedQuestions.value.length - 1) {
    currentQuestionIndex.value++;
    currentRoleIndex.value = 0;
    currentPdnIndex.value = 0;
    currentAdditionalPdnIndex.value = 0;
    currentAdditionalCodIndex.value = 0;
    if (currentQuestion.value?.isPdnStep) {
      currentPdn.value =
        pdnList.value.length > 0
          ? { ...pdnList.value[0], categories_subjects_input: "", categories_pdn_input: "", processing_methods_input: "", list_actions_input: "", legal_basis_input: "" }
          : {
              target: "",
              categories_subjects: [],
              categories_subjects_input: "",
              categories_pdn: [],
              categories_pdn_input: "",
              processing_methods: [],
              processing_methods_input: "",
              list_actions: [],
              list_actions_input: "",
              legal_basis: [],
              legal_basis_input: "",
            };
    }
    showQuestionPopup.value = false;
    setTimeout(() => {
      showQuestionPopup.value = true;
      saveQuestionnaireState();
    }, 100);
  } else if (isCurrentQuestionAnswered.value) {
    generateDocuments();
  }
};

const prevQuestion = () => {
  
  if (currentStep.value === 4) {
    prevAdditionalPdn();
    return;
  }
  if (currentStep.value === 5) {
    prevAdditionalCod();
    return;
  }

  if (currentQuestionIndex.value > 0) {
    currentQuestionIndex.value--;
    currentRoleIndex.value = 0;
    currentPdnIndex.value = 0;
    currentAdditionalPdnIndex.value = 0;
    currentAdditionalCodIndex.value = 0;
    if (currentQuestion.value?.isPdnStep) {
      currentPdn.value =
        pdnList.value.length > 0
          ? { ...pdnList.value[0], categories_subjects_input: "", categories_pdn_input: "", processing_methods_input: "", list_actions_input: "", legal_basis_input: "" }
          : {
              target: "",
              categories_subjects: [],
              categories_subjects_input: "",
              categories_pdn: [],
              categories_pdn_input: "",
              processing_methods: [],
              processing_methods_input: "",
              list_actions: [],
              list_actions_input: "",
              legal_basis: [],
              legal_basis_input: "",
            };
    }
    showQuestionPopup.value = false;
    setTimeout(() => {
      showQuestionPopup.value = true;
      saveQuestionnaireState();
    }, 100);
  }
};

const startQuestionnaire = async () => {
  if (!isSubscriptionValid.value) {
    console.log('Subscription invalid');
    emit("upgrade-subscription");
    return;
  }

  console.log('Starting questionnaire for companyType:', companyType.value);
  const savedStateStr = localStorage.getItem(`rkn-docs_state_${companyInn.value}`);
  let useSaved = false;
  let savedId = null;
  if (savedStateStr) {
    const parsedState = JSON.parse(savedStateStr);
    savedId = parsedState.selectedQuestionnaireId;
    if (companyType.value === "ЮЛ" && savedId === 1 || companyType.value === "ИП" && (savedId === 2 || savedId === 3)) {
      useSaved = true;
    }
  }

  if (useSaved && savedId) {
    console.log('Using saved questionnaire:', savedId);
    selectedQuestionnaireId.value = savedId;
    selectedQuestionnaire.value = questionnaires.value.find(q => q.id === savedId);
    if (!selectedQuestionnaire.value) {
      console.error('Saved questionnaire not found:', savedId);
      errorMessage.value = 'Сохраненная анкета не найдена.';
      return;
    }
    hasStaff.value = !selectedQuestionnaire.value.title.includes('без сотрудников');
    if (selectedQuestionnaireId.value === 3) {
      hasStaff.value = true;
    }
    await loadQuestions(savedId);
    const hasGenerated = await checkGeneratedDocs(savedId);
    if (hasGenerated) {
      isCompleted.value = true;
    } else {
      showQuestionPopup.value = true;
    }
    isSelecting.value = false;
  } else {
    if (savedStateStr) {
      console.log('Clearing old saved state');
      localStorage.removeItem(`rkn-docs_state_${companyInn.value}`);
      localStorage.removeItem(`rkn-docs_answers_${companyInn.value}`);
    }
    if (companyType.value === "ЮЛ") {
      const ulQ = questionnaires.value.find(q => q.key === "ul");
      if (ulQ) {
        console.log('Starting ЮЛ questionnaire:', ulQ.id);
        selectedQuestionnaireId.value = ulQ.id;
        selectedQuestionnaire.value = ulQ;
        hasStaff.value = true;
        await loadQuestions(ulQ.id);
        const hasGenerated = await checkGeneratedDocs(ulQ.id);
        if (!hasGenerated) {
          showQuestionPopup.value = true;
        }
        isSelecting.value = false;
      } else {
        console.error('ЮЛ questionnaire not found');
        errorMessage.value = 'Анкета для ЮЛ не найдена.';
      }
    } else if (companyType.value === "ИП") {
      console.log('Showing staff prompt for ИП');
      showStaffPrompt.value = true;
      isSelecting.value = false;
    } else {
      console.log('No company type, showing selection');
      isSelecting.value = true;
    }
  }
  isStarted.value = true;
  saveQuestionnaireState();
};

const saveAnswer = (question) => {
  try {
    const savedData = JSON.parse(
      localStorage.getItem(`rkn-docs_answers_${companyInn.value}`) || "{}"
    );
    let answer = question.user_answer;
    if (question.type_answer === 'int') {
      answer = parseInt(answer, 10); 
    }
    if ((question.id === 18 || question.key_question === 'date_created') && answer) { 
      answer = formatDate(answer);
    }
    savedData[question.key_question] = answer;
    localStorage.setItem(
      `rkn-docs_answers_${companyInn.value}`,
      JSON.stringify(savedData)
    );
  } catch (error) {
    console.error("Ошибка при сохранении ответа:", error);
    errorMessage.value = "Ошибка при сохранении ответа.";
  }
};

const addListItem = (question) => {
  if (!question.newItem || question.newItem.trim() === "") return;
  if (!Array.isArray(question.user_answer)) question.user_answer = [];
  const newItem = question.newItem.trim();
  const capitalizedItem = capitalizeFirstLetter(newItem);
  if (!question.user_answer.includes(capitalizedItem)) {
    question.user_answer.push(capitalizedItem);
  }
  question.newItem = "";
  saveAnswer(question);
};

const removeListItem = (question, index) => {
  if (Array.isArray(question.user_answer)) {
    question.user_answer.splice(index, 1);
    saveAnswer(question);
  }
};

const addStaff = () => {
  if (selectedStaff.value !== 'new') return;

  const role = roleSteps.value[currentRoleIndex.value].role;
  if (staffList.value.some(s => s.role?.includes(role))) {
    errorMessage.value = `Роль "${role}" уже назначена другому сотруднику.`;
    return;
  }

  let roles = [role];
  if (isSoloStaff.value) {
    roles.push("Ответственный за обработку персональных данных", "Администратор информационной безопасности");
  }

  const newStaffEntry = {
    name: currentName.value.trim(),
    surname: currentSurname.value.trim(),
    patronymic: currentPatronymic.value?.trim() || "",
    post: currentPost.value.trim(),
    role: roles,
  };

  staffList.value.push(newStaffEntry);

  if (!isSoloStaff.value && currentRoleIndex.value === 1) {
    commissionMembers.value.push(staffList.value.length - 1);
  }

  updateStaffAnswer();

  // Очищаем форму
  currentName.value = '';
  currentSurname.value = '';
  currentPatronymic.value = '';
  currentPost.value = '';

  errorMessage.value = "";
};

watch(selectedStaff, (newVal) => {
  if (newVal === 'new') {
    currentName.value = '';
    currentSurname.value = '';
    currentPatronymic.value = '';
    currentPost.value = '';
  } else if (newVal !== null && staffList.value[newVal]) {
    const staff = staffList.value[newVal];
    currentName.value = staff.name || '';
    currentSurname.value = staff.surname || '';
    currentPatronymic.value = staff.patronymic || '';
    currentPost.value = staff.post || '';
  }
});

const assignRoleToSelectedStaff = () => {
  if (selectedStaff.value === 'new' || selectedStaff.value === null) return;

  const index = parseInt(selectedStaff.value);
  const staff = staffList.value[index];
  const role = roleSteps.value[currentRoleIndex.value].role;

  if (staff.role.includes(role)) return;

  if (staffList.value.some((s, i) => i !== index && s.role?.includes(role))) {
    errorMessage.value = `Роль "${role}" уже назначена другому сотруднику.`;
    return;
  }

  staff.role.push(role);

  if (isSoloStaff.value) {
    const extraRoles = ["Ответственный за обработку персональных данных", "Администратор информационной безопасности"];
    extraRoles.forEach(r => {
      if (!staff.role.includes(r)) staff.role.push(r);
    });
  }

  if (!isSoloStaff.value && role === "Ответственный за обработку персональных данных") {
    if (!commissionMembers.value.includes(index)) {
      commissionMembers.value.push(index);
    }
  }

  updateStaffAnswer();
  errorMessage.value = "";
};

const updateStaffAnswer = () => {
  try {
    const savedData = JSON.parse(
      localStorage.getItem(`rkn-docs_answers_${companyInn.value}`) || "{}"
    );
    savedData.staff = staffList.value.map((staff) => ({
      name: staff.name?.trim() || "",
      surname: staff.surname?.trim() || "",
      patronymic: staff.patronymic?.trim() || "",
      post: staff.post?.trim() || "",
      role: Array.isArray(staff.role) ? staff.role : [],
    }));
    savedData.commissionMembers = commissionMembers.value;
    localStorage.setItem(
      `rkn-docs_answers_${companyInn.value}`,
      JSON.stringify(savedData)
    );
  } catch (error) {
    console.error("Ошибка при сохранении данных сотрудников:", error);
    errorMessage.value = "Ошибка при сохранении данных сотрудников.";
  }
};

const updateCommission = () => {
  const responsibleIndex = staffList.value.findIndex((staff) =>
    staff.role.includes("Ответственный за обработку персональных данных")
  );
  if (
    responsibleIndex !== -1 &&
    !commissionMembers.value.includes(responsibleIndex)
  ) {
    commissionMembers.value.push(responsibleIndex);
  }
  updateStaffAnswer();
};

const checkGeneratedDocs = async (qId = selectedQuestionnaireId.value) => {
  if (!qId) {
    console.error('No questionnaire ID provided');
    return false;
  }
  try {
    console.log('Checking generated docs for questionnaire:', qId);
    const response = await companyService.downloadRknDocs(qId, { company_id: companyId.value, counteragent_id: 0, purchase_id: 0 });
    console.log('Check generated docs response:', response);
    if (response.status === 200) {
      isCompleted.value = true;
      return true;
    }
  } catch (error) {
    console.error('Error checking generated docs:', error);
    if (error.response?.status === 404) {
      isCompleted.value = false;
    } else if (error.response?.status === 403) {
      emit("upgrade-subscription");
      errorMessage.value = "Отсутствует подписка на компанию.";
    } else {
      errorMessage.value = "Ошибка при проверке статуса документов.";
    }
    return false;
  }
  return false;
};

const loadQuestions = async (questionnaireId = selectedQuestionnaireId.value) => {
  if (!questionnaireId) return;
  try {
    loading.value = true;
    console.log('Loading questions for companyId:', companyId.value, 'questionnaireId:', questionnaireId);
    const response = await companyService.getRknQuestions(questionnaireId, { company_id: companyId.value, counteragent_id: 0, purchase_id: 0 });
    console.log('Questions response:', response.data);
    const questionsResp = response.data;

    const isDateField = (q) => q.type_answer === 'date' || q.id === 18 || q.key_question === 'date_created';
    
    if (Array.isArray(questionsResp.staff) && questionsResp.staff[0] && Array.isArray(questionsResp.staff[0])) {
      staffQuestions.value = questionsResp.staff[0].map(q => ({...q, answer_options: q.options || [], user_answer: isDateField(q) ? formatDate(q.preliminary_answer) || null : q.preliminary_answer || null}));
      
    } else {
      staffQuestions.value = (questionsResp.staff || []).map(q => ({...q, answer_options: q.options || [], user_answer: isDateField(q) ? formatDate(q.preliminary_answer) || null : q.preliminary_answer || null}));
    }

    
    if (Array.isArray(questionsResp.pdn) && questionsResp.pdn[0] && Array.isArray(questionsResp.pdn[0])) {
      pdnQuestions.value = questionsResp.pdn[0].map(q => ({...q, answer_options: q.options || [], user_answer: isDateField(q) ? formatDate(q.preliminary_answer) || null : q.preliminary_answer || null}));
      
      pdnList.value = questionsResp.pdn.map((subList, idx) => {
        const answers = subList.map(q => q.preliminary_answer).filter(Boolean);
        return { id: idx + 1, answers }; 
      });
    } else {
      pdnQuestions.value = (questionsResp.pdn || []).map(q => {
        const presetAnswers = [
          { id: 15, answer: "Для работы системы" },
          { id: 16, answer: ["сотрудники"] },
          { id: 17, answer: ["фамилия"] },
          { id: 32, answer: [] },
          { id: 33, answer: [] },
          { id: 34, answer: [] }
        ];
        const preset = presetAnswers.find(p => p.id === q.id);
        if (preset && !q.preliminary_answer) {
          q.preliminary_answer = preset.answer;
        }
        return { ...q, answer_options: q.options || [], user_answer: isDateField(q) ? formatDate(q.preliminary_answer) || null : q.preliminary_answer || null };
      });
    }

    
    if (Array.isArray(questionsResp.additional_pdn) && questionsResp.additional_pdn[0] && Array.isArray(questionsResp.additional_pdn[0])) {
      additionalPdnQuestionsTemplate.value = questionsResp.additional_pdn[0].map(q => ({...q, answer_options: q.options || [], user_answer: isDateField(q) ? formatDate(q.preliminary_answer) || null : null}));
      additionalPdnInstances.value = questionsResp.additional_pdn.map((subList, idx) => ({
        instanceId: idx + 1,
        questions: subList.map(q => ({...q, answer_options: q.options || [], user_answer: isDateField(q) ? formatDate(q.preliminary_answer) || null : q.preliminary_answer || null}))
      }));
    } else {
      additionalPdnQuestionsTemplate.value = (questionsResp.additional_pdn || []).map(q => ({...q, answer_options: q.options || [], user_answer: isDateField(q) ? formatDate(q.preliminary_answer) || null : null}));
      if (additionalPdnQuestionsTemplate.value.length > 0) {
        additionalPdnInstances.value = [{ instanceId: 1, questions: additionalPdnQuestionsTemplate.value.map(q => ({...q, user_answer: isDateField(q) ? formatDate(q.preliminary_answer) || null : q.preliminary_answer || null})) }];
      }
    }

    
    if (Array.isArray(questionsResp.additional_cod) && questionsResp.additional_cod[0] && Array.isArray(questionsResp.additional_cod[0])) {
  additionalCodQuestionsTemplate.value = questionsResp.additional_cod[0].map(q => ({
    ...q,
    answer_options: q.options || [],
    user_answer: isDateField(q) ? formatDate(q.preliminary_answer) || null : q.preliminary_answer || null
  }));
  additionalCodInstances.value = questionsResp.additional_cod.map((subList, idx) => ({
    instanceId: idx + 1,
    questions: subList.map(q => ({
      ...q,
      answer_options: q.options || [],
      user_answer: isDateField(q) ? formatDate(q.preliminary_answer) || null : q.preliminary_answer || null
    }))
  }));
} else {
  additionalCodQuestionsTemplate.value = (questionsResp.additional_cod || []).map(q => ({
    ...q,
    answer_options: q.options || [],
    user_answer: isDateField(q) ? formatDate(q.preliminary_answer) || null : null
  }));
  if (additionalCodQuestionsTemplate.value.length > 0) {
    additionalCodInstances.value = [{
      instanceId: 1,
      questions: additionalCodQuestionsTemplate.value.map(q => ({
        ...q,
        user_answer: isDateField(q) ? formatDate(q.preliminary_answer) || null : q.preliminary_answer || null
      }))
    }];
  }
}

    questionsData.value = [
      (questionsResp.company || []).map(q => ({
        ...q,
        user_answer: isDateField(q) ? formatDate(q.preliminary_answer) || null : q.preliminary_answer || null,
        answer_options: q.options || []
      })),
      (questionsResp.additional || []).map(q => ({
        ...q,
        user_answer: isDateField(q) ? formatDate(q.preliminary_answer) || null : q.preliminary_answer || null,
        answer_options: q.options || []
      })),
      hasStaff.value ? staffQuestions.value : [{
        id: 0,
        key_question: "staff_step",
        question: "Организация без сотрудников",
        type_answer: "staff",
        isStaffStep: true,
        user_answer: null,
      }],
      pdnQuestions.value.length > 0 ? pdnQuestions.value : [{
        id: 1,
        key_question: "pdn_step",
        question: "Укажите данные персональных данных",
        type_answer: "pdn",
        isPdnStep: true,
        user_answer: null,
      }],
      additionalPdnQuestionsTemplate.value, 
      additionalCodQuestionsTemplate.value, 
    ];
    console.log('questionsData after load:', questionsData.value);
    loadSavedAnswers();
    initializeStaff();
    await loadPreliminaryData();
    initializePdn();
    
  } catch (error) {
    console.error("Ошибка при загрузке вопросов:", error);
    errorMessage.value = "Не удалось загрузить вопросы.";
  } finally {
    loading.value = false;
  }
};


const loadSavedAnswers = () => {
  try {
    const savedData = localStorage.getItem(`rkn-docs_answers_${companyInn.value}`);
    if (savedData) {
      const parsedData = JSON.parse(savedData);
      questionsData.value.forEach((category) => {
        category.forEach((question) => {
          if (parsedData[question.key_question] !== undefined) {
            const isDate = question.type_answer === 'date' || question.id === 18 || question.key_question === 'date_created';
            question.user_answer = isDate ? formatDate(parsedData[question.key_question]) || null : parsedData[question.key_question];
          }
        });
      });
      if (parsedData.staff && Array.isArray(parsedData.staff)) {
        staffList.value = parsedData.staff;
      }
      if (
        parsedData.commissionMembers &&
        Array.isArray(parsedData.commissionMembers)
      ) {
        commissionMembers.value = parsedData.commissionMembers;
      }
      if (parsedData.pdn && Array.isArray(parsedData.pdn)) {
        pdnList.value = parsedData.pdn;
        currentPdn.value =
          pdnList.value.length > 0
            ? { ...pdnList.value[0], categories_subjects_input: "", categories_pdn_input: "", processing_methods_input: "", list_actions_input: "", legal_basis_input: "" }
            : {
                target: "",
                categories_subjects: [],
                categories_subjects_input: "",
                categories_pdn: [],
                categories_pdn_input: "",
                processing_methods: [],
                processing_methods_input: "",
                list_actions: [],
                list_actions_input: "",
                legal_basis: [],
                legal_basis_input: "",
              };
      }
      if (parsedData.additional_pdn && Array.isArray(parsedData.additional_pdn)) {
        additionalPdnInstances.value = parsedData.additional_pdn.map((answers, idx) => {
          const inst = { instanceId: idx + 1, questions: additionalPdnQuestionsTemplate.value.map(q => ({...q})) };
          answers.forEach(answer => {
            const q = inst.questions.find(qq => qq.id === answer.id);
            if (q) {
              const isDate = q.type_answer === 'date' || q.id === 18 || q.key_question === 'date_created';
              q.user_answer = isDate ? formatDate(answer.answer) || null : answer.answer;
            }
          });
          return inst;
        });
      }
      if (parsedData.additional_cod && Array.isArray(parsedData.additional_cod)) {
        additionalCodInstances.value = parsedData.additional_cod.map((answers, idx) => {
          const inst = { instanceId: idx + 1, questions: additionalCodQuestionsTemplate.value.map(q => ({...q})) };
          answers.forEach(answer => {
            const q = inst.questions.find(qq => qq.id === answer.id);
            if (q) {
              const isDate = q.type_answer === 'date' || q.id === 18 || q.key_question === 'date_created';
              q.user_answer = isDate ? formatDate(answer.answer) || null : answer.answer;
            }
          });
          return inst;
        });
      }
    }
  } catch (error) {
    console.error("Ошибка при загрузке сохраненных ответов:", error);
    errorMessage.value = "Ошибка при загрузке сохраненных ответов.";
  }
};

const initializePdn = () => {
  try {
    const savedData = localStorage.getItem(`rkn-docs_answers_${companyInn.value}`);
    if (savedData) {
      const parsedData = JSON.parse(savedData);
      if (
        parsedData.pdn &&
        Array.isArray(parsedData.pdn) &&
        parsedData.pdn.length > 0
      ) {
        pdnList.value = parsedData.pdn.map((pdn) => ({
          target: pdn.target || "",
          categories_subjects: Array.isArray(pdn.categories_subjects)
            ? pdn.categories_subjects
            : [],
          categories_subjects_input: "",
          categories_pdn: Array.isArray(pdn.categories_pdn)
            ? pdn.categories_pdn
            : [],
          categories_pdn_input: "",
          processing_methods: Array.isArray(pdn.processing_methods) ? pdn.processing_methods : [],
          processing_methods_input: "",
          list_actions: Array.isArray(pdn.list_actions) ? pdn.list_actions : [],
          list_actions_input: "",
          legal_basis: Array.isArray(pdn.legal_basis) ? pdn.legal_basis : [],
          legal_basis_input: "",
        }));
        currentPdn.value = { ...pdnList.value[0], categories_subjects_input: "", categories_pdn_input: "", processing_methods_input: "", list_actions_input: "", legal_basis_input: "" };
        return;
      }
    }
    pdnList.value = [
      {
        target: "",
        categories_subjects: [],
        categories_subjects_input: "",
        categories_pdn: [],
        categories_pdn_input: "",
        processing_methods: [],
        processing_methods_input: "",
        list_actions: [],
        list_actions_input: "",
        legal_basis: [],
        legal_basis_input: "",
      },
    ];
    currentPdn.value = { ...pdnList.value[0] };
  } catch (error) {
    console.error("Ошибка при инициализации данных ПД:", error);
    errorMessage.value = "Ошибка при инициализации данных ПД.";
  }
};

const saveQuestionnaireState = () => {
  try {
    const state = {
      isStarted: isStarted.value,
      currentQuestionIndex: currentQuestionIndex.value,
      currentRoleIndex: currentRoleIndex.value,
      currentPdnIndex: currentPdnIndex.value,
      currentAdditionalPdnIndex: currentAdditionalPdnIndex.value,
      currentAdditionalCodIndex: currentAdditionalCodIndex.value,
      selectedQuestionnaireId: selectedQuestionnaireId.value,
    };
    localStorage.setItem(`rkn-docs_state_${companyInn.value}`, JSON.stringify(state));
  } catch (error) {
    console.error("Ошибка при сохранении состояния анкеты:", error);
    errorMessage.value = "Ошибка при сохранении состояния анкеты.";
  }
};

const loadSavedState = () => {
  try {
    const savedStateStr = localStorage.getItem(`rkn-docs_state_${companyInn.value}`);
    if (savedStateStr) {
      const parsedState = JSON.parse(savedStateStr);
      currentQuestionIndex.value = Math.min(
        parsedState.currentQuestionIndex || 0,
        flattenedQuestions.value.length - 1
      );
      currentRoleIndex.value = parsedState.currentRoleIndex || 0;
      currentPdnIndex.value = parsedState.currentPdnIndex || 0;
      currentAdditionalPdnIndex.value = parsedState.currentAdditionalPdnIndex || 0;
      currentAdditionalCodIndex.value = parsedState.currentAdditionalCodIndex || 0;
    }
  } catch (error) {
    console.error("Ошибка при загрузке сохраненного состояния:", error);
  }
};

const generateDocuments = async () => {
  if (!isSubscriptionValid.value) {
    emit("upgrade-subscription");
    errorMessage.value = "Подписка на компанию не активна.";
    return;
  }
  if (!selectedQuestionnaireId.value) {
    errorMessage.value = "Не выбрана анкета.";
    return;
  }
  try {
    generatingDocs.value = true;
    errorMessage.value = "";
    const data = prepareFormData();
    const payload = {
      body: {
        company_id: Number(companyId.value),
        counteragent_id: 0,
        purchase_id: 0
      },
      data,
    };

    console.log("Отправляемый payload:", JSON.stringify(payload, null, 2));

    const response = await companyService.generateRknDocument(selectedQuestionnaireId.value, payload);

    if (response.status === 201) {
      isCompleted.value = true;
      saveQuestionnaireState();
      emit("update:questionnaire");
      console.log("Документы успешно сгенерированы");
    } else if (response.status === 200) {
    }
  } catch (error) {
    console.error("Ошибка при генерации документов:", {
      status: error.response?.status,
      data: error.response?.data,
      message: error.message,
    });
    if (error.response?.status === 403) {
      emit("upgrade-subscription");
      errorMessage.value = "Отсутствует подписка на компанию.";
    } else if (error.response?.status === 400) {
      errorMessage.value = "Не передан обязательный параметр: ID компании.";
    } else if (error.response?.status === 404) {
      errorMessage.value = "Не найдены компания или заявка.";
    } else if (error.response?.status === 422) {
      errorMessage.value = error.response?.data?.detail
        ? Array.isArray(error.response.data.detail)
          ? `Ошибки валидации:\n${error.response.data.detail
              .map((d) => `${d.loc?.join(".") || "неизвестное поле"}: ${d.msg}`)
              .join("\n")}`
          : `Ошибка валидации: ${error.response.data.detail}`
        : "Ошибка валидации входных данных.";
    } else {
      errorMessage.value = `Внутренняя ошибка сервера: ${JSON.stringify(
        error.response?.data || error.message
      )}`;
    }
  } finally {
    generatingDocs.value = false;
  }
};

const prepareFormData = () => {
  if (!companyId.value) {
    errorMessage.value = "ID компании не указан.";
    throw new Error("ID компании не указан.");
  }

  const data = {
    company: [],
    additional: [],
    staff: [],
    pdn: [],
    additional_pdn: [],
    additional_cod: [],
  };

  
  questionsData.value[0]?.forEach((question) => {
    if (isQuestionAnswered(question)) {
      let answer = question.user_answer;
      if (question.type_answer === 'int') {
        answer = parseInt(answer, 10); 
      }
      if (question.type_answer === 'list') {
        answer = Array.isArray(answer) ? [...answer] : [];
      }
      if ((question.id === 18 || question.key_question === 'date_created') && answer) {
        answer = formatDate(answer);
      }
      if (question.key_question === 'count_subjects' && answer !== null && answer !== undefined) {
        const numValue = parseInt(answer, 10);
        if (!isNaN(numValue)) {
          answer = numValue > 100000 ? 'Более 100 000' : 'Менее 100 000';
        }
      }
      data.company.push({
        id: question.id,
        key_question: question.key_question,
        answer: answer
      });
    }
  });

  
  const innQuestion = data.company.find(q => q.key_question === 'inn');
  if (!innQuestion && companyInn.value) {
    const innQ = questionsData.value[0].find(q => q.key_question === 'inn');
    if (innQ) {
      data.company.push({
        id: innQ.id,
        key_question: 'inn',
        answer: companyInn.value
      });
    }
  }

  const ogrnDateQuestion = data.company.find(q => q.key_question === 'ogrn_date');
  if (!ogrnDateQuestion) {
    const today = new Date().toISOString().split('T')[0]; 
    const ogrnDateQ = questionsData.value[0].find(q => q.key_question === 'ogrn_date') || { id: 999 };
    data.company.push({
      id: ogrnDateQ.id,
      key_question: 'ogrn_date',
      answer: today
    });
  }

  
  const fullNameQ = data.company.find(q => q.key_question === 'full_name');
  const addressQ = data.company.find(q => q.key_question === 'address');
  if (!fullNameQ || !addressQ) {
    errorMessage.value = "Заполните все обязательные поля компании (название, адрес).";
    throw new Error("Missing required company fields.");
  }

  
  questionsData.value[1]?.forEach((question) => {
    if (isQuestionAnswered(question)) {
      let answer = question.user_answer;
      if (question.type_answer === 'int') {
        answer = parseInt(answer, 10);
      }
      if (question.type_answer === 'list') {
        answer = Array.isArray(answer) ? [...answer] : [];
      }
      if (question.key_question === "date_preparation_documents" && answer) {
        answer = formatDate(answer);
      }
      data.additional.push({
        id: question.id,
        key_question: question.key_question,
        answer: answer
      });
    }
  });

  if (!data.additional.find(q => q.key_question === 'date_preparation_documents')) {
    const today = new Date().toISOString().split('T')[0];
    const dateQ = questionsData.value[1].find(q => q.key_question === 'date_preparation_documents');
    if (dateQ) {
      data.additional.push({
        id: dateQ.id,
        key_question: 'date_preparation_documents',
        answer: today
      });
    }
  }

  
  if (hasStaff.value) {
    let validStaff = staffList.value.filter(
      (staff) =>
        staff.name?.trim() &&
        staff.surname?.trim() &&
        staff.post?.trim() &&
        Array.isArray(staff.role) &&
        staff.role.length > 0
    );
    if (validStaff.length === 0) {
      errorMessage.value = "Добавьте хотя бы одного сотрудника с указанием имени, фамилии, должности и роли.";
      throw new Error("No valid staff members.");
    }
    data.staff = validStaff.map((staff) => 
      staffQuestions.value.map(q => ({
        id: q.id,
        key_question: q.key_question,
        answer: getStaffField(staff, q.key_question)
      }))
    );
    console.log('Prepared staff data for backend:', data.staff); 
    if (!isSoloStaff.value && commissionMembers.value.length > 0) {
      data.commission = commissionMembers.value.map(idx => idx + 1);
    }
  } else {
    data.staff = [];
  }

  
  const validPdn = pdnList.value.filter(
    (pdn) =>
      pdn.target?.trim() &&
      Array.isArray(pdn.categories_subjects) &&
      pdn.categories_subjects.length > 0 &&
      Array.isArray(pdn.categories_pdn) &&
      pdn.categories_pdn.length > 0
  );
  if (validPdn.length === 0) {
    errorMessage.value = "Добавьте хотя бы одну цель обработки персональных данных.";
    throw new Error("No valid pdn entries.");
  }
  data.pdn = validPdn.map((pdn) => 
    pdnQuestions.value.map(q => ({
      id: q.id,
      key_question: q.key_question,
      answer: getPdnField(pdn, q.key_question)
    }))
  );

  
  
  if (additionalPdnInstances.value.length > 0) {
    data.additional_pdn = additionalPdnInstances.value.map((inst) => 
      inst.questions.map(q => ({
        id: q.id,
        key_question: q.key_question,
        answer: q.user_answer
      })).filter(a => a.answer !== null && a.answer !== undefined)
    ).filter(inst => inst.length > 0);
  } else {
    
    data.additional_pdn = [[
      { id: 42, key_question: "premises", answer: "Бухгалтерия" },
      { id: 43, key_question: "premises_categories_pdn", answer: ["приказы по личному составу", "личные карточки сотрудников"] }
    ]];
  }

  
  
  if (additionalCodInstances.value.length > 0) {
    data.additional_cod = additionalCodInstances.value.map((inst) => 
      inst.questions.map(q => {
        let answer = q.user_answer;
        if (q.type_answer === 'bool') {
          answer = Boolean(answer);
        }
        if (q.type_answer === 'int') {
          answer = parseInt(answer, 10);
        }
        if (q.type_answer === 'list') {
          answer = Array.isArray(answer) ? [...answer] : [];
        }
        return {
          id: q.id,
          key_question: q.key_question,
          answer: answer
        };
      }).filter(a => a.answer !== null && a.answer !== undefined)
    ).filter(inst => inst.length > 0);
  } else {
    
    data.additional_cod = [[
      { id: 44, key_question: "cod_country", answer: "Российская Федерация" },
      { id: 45, key_question: "cod_address", answer: "" },
      { id: 46, key_question: "cod_owner", answer: true }
    ]];
  }

  return data;
};

const loadPreliminaryData = async () => {
  try {
    const response = await companyService.getRknQuestions(selectedQuestionnaireId.value, { 
      company_id: companyId.value, 
      counteragent_id: 0, 
      purchase_id: 0 
    });
    
    
    const companyQuestions = response.data.company || [];
    const ogrnDateQuestion = companyQuestions.find(q => q.key_question === 'ogrn_date');
    
    if (ogrnDateQuestion && ogrnDateQuestion.preliminary_answer) {
      
      const savedData = JSON.parse(
        localStorage.getItem(`rkn-docs_answers_${companyInn.value}`) || "{}"
      );
      savedData.ogrn_date = formatDate(ogrnDateQuestion.preliminary_answer);
      localStorage.setItem(
        `rkn-docs_answers_${companyInn.value}`,
        JSON.stringify(savedData)
      );
    }
  } catch (error) {
    console.error("Ошибка при загрузке предварительных данных:", error);
  }
};

const downloadDocuments = async () => {
  if (!isSubscriptionValid.value) {
    emit("upgrade-subscription");
    return;
  }
  if (!selectedQuestionnaireId.value) {
    errorMessage.value = "Не выбрана анкета.";
    return;
  }
  try {
    downloadingDocs.value = true;
    errorMessage.value = "";
    const response = await companyService.downloadRknDocs(selectedQuestionnaireId.value, { company_id: companyId.value, counteragent_id: 0, purchase_id: 0 });
    if (response.status === 200) {
      const url = window.URL.createObjectURL(new Blob([response.data]));
      const link = document.createElement("a");
      link.href = url;
      link.setAttribute("download", `rkn_documents_${companyInn.value}.zip`);
      document.body.appendChild(link);
      link.click();
      link.remove();
      window.URL.revokeObjectURL(url);
      isCompleted.value = true; 
    }
  } catch (error) {
  console.error("Ошибка при скачивании документов:", {
    status: error.response?.status,
    data: error.response?.data,
    message: error.message,
  });
  if (error.response?.status === 403) {
    emit("upgrade-subscription");
  }
  errorMessage.value =
    error.response?.status === 403
      ? "Отсутствует подписка на компанию."
      : error.response?.status === 400
      ? "Не передан обязательный параметр: ИНН"
      : error.response?.status === 404
      ? "Не найдены компания или заявка."
      : error.response?.status === 422
      ? error.response?.data?.detail
        ? Array.isArray(error.response.data.detail)
          ? `Ошибки валидации:\n${error.response.data.detail
              .map((d) => `${d.loc?.join(".") || "неизвестное поле"}: ${d.msg}`)
              .join("\n")}`
          : `Ошибка валидации: ${error.response.data.detail}`
        : "Ошибка валидации входных данных."
      : `Внутренняя ошибка сервера: ${JSON.stringify(error.response?.data || error.message)}`;
} finally {
    downloadingDocs.value = false;
  }
};

const downloadNotification = async () => {
  if (!isSubscriptionValid.value) {
    emit("upgrade-subscription");
    return;
  }
  if (!selectedQuestionnaireId.value) {
    errorMessage.value = "Не выбрана анкета.";
    return;
  }
  try {
    downloadingNotification.value = true;
    errorMessage.value = "";
    const response = await companyService.downloadRknNotification(selectedQuestionnaireId.value, { company_id: companyId.value, counteragent_id: 0, purchase_id: 0 });
    if (response.status === 200) {
      const url = window.URL.createObjectURL(new Blob([response.data]));
      const link = document.createElement("a");
      link.href = url;
      link.setAttribute("download", `rkn_notification_${companyInn.value}.zip`);
      document.body.appendChild(link);
      link.click();
      link.remove();
      window.URL.revokeObjectURL(url);
      isCompleted.value = true; 
    }
  } catch (error) {
  console.error("Ошибка при скачивании уведомления:", {
    status: error.response?.status,
    data: error.response?.data,
    message: error.message,
  });
  if (error.response?.status === 403) {
    emit("upgrade-subscription");
  }
  errorMessage.value =
    error.response?.status === 403
      ? "Отсутствует подписка на компанию."
      : error.response?.status === 400
      ? "Не передан обязательный параметр: ИНН"
      : error.response?.status === 404
      ? "Не найдены компания или заявка."
      : error.response?.status === 422
      ? error.response?.data?.detail
        ? Array.isArray(error.response.data.detail)
          ? `Ошибки валидации:\n${error.response.data.detail
              .map((d) => `${d.loc?.join(".") || "неизвестное поле"}: ${d.msg}`)
              .join("\n")}`
          : `Ошибка валидации: ${error.response.data.detail}`
        : "Ошибка валидации входных данных."
      : `Внутренняя ошибка сервера: ${JSON.stringify(error.response?.data || error.message)}`;
} finally {
    downloadingNotification.value = false;
  }
};

const resetForm = () => {
  questionsData.value.forEach((category, index) => {
    category.forEach((question) => {
      if (question.type_answer === "list") {
        question.user_answer = [];
        question.newItem = "";
      } else {
        question.user_answer = null;
      }
    });
  });
  staffList.value = [];
  commissionMembers.value = [];
  pdnList.value = [
    {
      target: "",
      categories_subjects: [],
      categories_subjects_input: "",
      categories_pdn: [],
      categories_pdn_input: "",
      processing_methods: [],
      processing_methods_input: "",
      list_actions: [],
      list_actions_input: "",
      legal_basis: [],
      legal_basis_input: "",
    },
  ];
  currentPdn.value = { ...pdnList.value[0] };
  additionalPdnInstances.value = [];
  additionalCodInstances.value = [];
  currentQuestionIndex.value = 0;
  currentRoleIndex.value = 0;
  currentPdnIndex.value = 0;
  currentAdditionalPdnIndex.value = 0;
  currentAdditionalCodIndex.value = 0;
  showQuestionPopup.value = false;
  localStorage.removeItem(`rkn-docs_answers_${companyInn.value}`);
  localStorage.removeItem(`rkn-docs_state_${companyInn.value}`);
  errorMessage.value = "";
};

const restartForm = async () => {
  isCompleted.value = false;
  resetForm();
  isSelecting.value = false;
  showQuestionPopup.value = false;
  showStaffPrompt.value = false;

  if (companyType.value === "ЮЛ") {
    const ulQ = questionnaires.value.find(q => q.key === "ul");
    if (ulQ) {
      selectedQuestionnaireId.value = ulQ.id;
      selectedQuestionnaire.value = ulQ;
      hasStaff.value = true;
      await loadQuestions(ulQ.id);
      showQuestionPopup.value = true;
    }
  } else if (companyType.value === "ИП") {
    selectedQuestionnaireId.value = null;
    selectedQuestionnaire.value = null;
    hasStaff.value = true;
    showStaffPrompt.value = true;
  }

  
  if (selectedQuestionnaireId.value === 2 || selectedQuestionnaireId.value === 3) {
    staffList.value = [];
    pdnList.value = [
      {
        target: "",
        categories_subjects: [],
        categories_subjects_input: "",
        categories_pdn: [],
        categories_pdn_input: "",
        processing_methods: [],
        processing_methods_input: "",
        list_actions: [],
        list_actions_input: "",
        legal_basis: [],
        legal_basis_input: "",
      },
    ];
    currentPdn.value = { ...pdnList.value[0] };
    commissionMembers.value = [];
  }

  isStarted.value = true;
  saveQuestionnaireState();
};

const handlePayment = () => {
  paymentModal.value?.open(companyInn.value);
};

const openConfirmAssign = (company) => {
  pendingCompany.value = company;
  isAssignOpen.value = true;
};

const confirmAssignFromCard = async () => {
  if (!pendingCompany.value) return;
  assigning.value = true;
  try {
    await companyService.assignCompanyToSlot(pendingCompany.value.id);
    try {
      await companiesStore.fetchCompanies();
    } catch (e) {}
    try {
      await userProfileStore.fetchUserData();
    } catch (e) {}
    
    
    setTimeout(() => {
      window.location.reload();
    }, 1000);
    
  } catch (e) {
    console.error("Ошибка при добавлении в подписку:", e);
    errorMessage.value = "Ошибка при добавлении компании в PRO слот";
  } finally {
    assigning.value = false;
  }
};

const initializeStaff = () => {
  try {
    const savedData = localStorage.getItem(`rkn-docs_answers_${companyInn.value}`);
    if (savedData) {
      const parsedData = JSON.parse(savedData);
      if (
        parsedData.staff &&
        Array.isArray(parsedData.staff) &&
        parsedData.staff.length > 0
      ) {
        const uniqueStaff = [];
        const seen = new Set();
        parsedData.staff.forEach((staff) => {
          const key = `${staff.name || ""}|${staff.surname || ""}|${
            staff.patronymic || ""
          }`;
          if (!seen.has(key)) {
            seen.add(key);
            uniqueStaff.push({
              name: staff.name || "",
              surname: staff.surname || "",
              patronymic: staff.patronymic || "",
              post: staff.post || "",
              role: Array.isArray(staff.role)
                ? staff.role.map((role) => {
                    if (typeof role === "number") {
                      const roleMap = {
                        0: "Руководитель",
                        1: "Ответственный за обработку персональных данных",
                        2: "Администратор информационной безопасности",
                        3: "Член комиссии",
                        4: "Пользователь",
                      };
                      return roleMap[role] || role;
                    }
                    return role;
                  })
                : [],
            });
          }
        });
        staffList.value = uniqueStaff.length > 0 ? uniqueStaff : [];
        commissionMembers.value = parsedData.commissionMembers || [];
        return;
      }
    }
  } catch (error) {
    console.error("Ошибка при загрузке данных сотрудников:", error);
    errorMessage.value = "Ошибка при загрузке данных сотрудников.";
  }
  staffList.value = [];
  commissionMembers.value = [];
};

const formatDate = (dateString) => {
  if (!dateString) return null;
  
  let date = new Date(dateString);
  if (isNaN(date.getTime()) && dateString.includes('T')) {
    
    date = new Date(dateString.replace('Z', '+00:00'));
  }
  if (isNaN(date.getTime())) return null;
  const year = date.getFullYear();
  const month = String(date.getMonth() + 1).padStart(2, "0");
  const day = String(date.getDate()).padStart(2, "0");
  return `${year}-${month}-${day}`;
};
const formatDateDDMMGG = (dateString) => {
  if (!dateString) return null;
  
  let date = new Date(dateString);
  if (isNaN(date.getTime()) && dateString.includes('T')) {
    
    date = new Date(dateString.replace('Z', '+00:00'));
  }
  if (isNaN(date.getTime())) return null;
  const year = date.getFullYear();
  const month = String(date.getMonth() + 1).padStart(2, "0");
  const day = String(date.getDate()).padStart(2, "0");
  return `${day}.${month}.${year}`;
};

const setNoSite = (question) => {
  question.user_answer = '';
  saveAnswer(question);
};

watch(() => currentRoleIndex.value, (newVal) => {
  if (newVal === 3 && !isSoloStaff.value) {
    updateCommission();
  }
});

watch(showQuestionPopup, (newVal) => {
  if (newVal) {
    document.body.style.overflow = 'hidden';
  } else {
    document.body.style.overflow = '';
  }
}, { immediate: true });

onMounted(async () => {
  console.log('onMounted started');
  console.log('Props:', {
    company: props.company,
    companyFull: props.companyFull,
  });
  console.log('companyId:', companyId.value);

  loading.value = true;
  try {
    const companyResp = await companyService.getCompanyByInn(companyId.value);
    console.log('Fetched company by INN:', companyResp.data);
    companyInn.value = companyResp.data.info.inn;
    companyType.value = companyResp.data.info.type_company;

    const qResp = await companyService.getRknQuestionnaires({ company_id: Number(companyId.value) });
    questionnaires.value = qResp.data;
    console.log('Loaded questionnaires:', questionnaires.value);

    if (!userProfileStore.userData) {
      await userProfileStore.fetchUserData();
    }
    console.log('userProfileStore.userData:', userProfileStore.userData);
    try {
      await companiesStore.fetchCompanies();
    } catch (e) {
      console.error('Error fetching companies:', e);
    }

    if (!companyId.value) {
      console.error('companyId not found');
      errorMessage.value = 'ID компании не указан';
      return;
    }

    let generatedQId = null;
    for (const q of questionnaires.value) {
      try {
        await companyService.downloadRknDocs(q.id, { company_id: companyId.value, counteragent_id: 0, purchase_id: 0 });
        generatedQId = q.id;
        break;
      } catch (error) {
        if (error.response?.status !== 404) {
          console.error(`Error checking questionnaire ${q.id}:`, error);
        }
      }
    }

    if (generatedQId) {
      selectedQuestionnaireId.value = generatedQId;
      selectedQuestionnaire.value = questionnaires.value.find(q => q.id === generatedQId);
      hasStaff.value = !selectedQuestionnaire.value?.title.includes('без сотрудников');
      if (selectedQuestionnaireId.value === 3) {
        hasStaff.value = true;
      }
      isCompleted.value = true;
      isStarted.value = true;
    } else {
      isStarted.value = false;
    }

    if (!isCompleted.value && hasSavedProgress.value) {
      await resumeQuestionnaire();
    }
  } catch (error) {
    console.error('Error in onMounted:', error);
    errorMessage.value = 'Ошибка при инициализации анкеты.';
  } finally {
    loading.value = false;
    console.log('Final state:', {
      loading: loading.value,
      hasSubscription: hasSubscription.value,
      isCompanyInProSlot: isCompanyInProSlot.value,
      isStarted: isStarted.value,
      isCompleted: isCompleted.value,
      companyType: companyType.value,
      questionnaires: questionnaires.value,
      selectedQuestionnaireId: selectedQuestionnaireId.value,
      showStaffPrompt: showStaffPrompt.value,
      showQuestionPopup: showQuestionPopup.value,
    });
  }
});
</script>
<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
.popup-animate {
  animation: popupFadeIn 0.3s ease-out;
}
@keyframes popupFadeIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes shimmer {
  0% {
    transform: translateX(-100%);
  }
  100% {
    transform: translateX(100%);
  }
}

.animate-shimmer {
  animation: shimmer 1.5s infinite;
}

.custom-gradient {
  --gradient-blend-mode: normal;
  --gradient-blur: 200px;

  background: radial-gradient(at 80% 23%, #92d49d 0px, transparent 80%),
    radial-gradient(at 18% 79%, #4673d460 0px, transparent 80%), #fff;

  mix-blend-mode: var(--gradient-blend-mode);
  background-size: 150% 150%;
  animation: gradient-morph 4s ease infinite;
}

.frosted-backdrop {
  backdrop-filter: blur(var(--gradient-blur)) contrast(100%) brightness(100%);
  -webkit-backdrop-filter: blur(var(--gradient-blur)) contrast(100%)
    brightness(100%);
  transition: backdrop-filter 0.5s ease;
}

/* Анимация движения градиентов */
@keyframes gradient-morph {
  0% {
    background-position: 0% 0%, 100% 100%;
  }
  25% {
    background-position: 100% 0%, 0% 100%;
  }
  50% {
    background-position: 100% 100%, 0% 0%;
  }
  75% {
    background-position: 0% 100%, 100% 0%;
  }
  100% {
    background-position: 0% 0%, 100% 100%;
  }
}
</style>