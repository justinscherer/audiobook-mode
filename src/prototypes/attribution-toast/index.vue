<script setup lang="ts">
definePage({
  meta: {
    platform: 'web',
  },
})

import { computed, onBeforeUnmount, ref, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import {
  CdxButton,
  CdxDialog,
  CdxIcon,
  CdxMessage,
  CdxPopover,
  CdxTextArea,
  CdxToggleButton,
} from '@wikimedia/codex'
import { cdxIconVolumeUp } from '@wikimedia/codex-icons'

import ArticleLive from '@/components/article/ArticleLive.vue'
import ChromeWrapper from '@/components/chrome/ChromeWrapper.vue'
import MobileWrapper from '@/components/MobileWrapper.vue'
import { preservedQueryFromLocationQuery } from '@/appearance/url-query'
import { useConfig } from '@/composables/useConfig'
import { useWikiPageTitleQuery } from '@/composables/useWikiPageTitleQuery'
import {
  AUDIO_SEARCH_QUERY,
  DEFAULT_ARTICLE,
  SEARCH_ROUTE_SEGMENT,
  hasAudio,
} from '../audiobook-mode/audioArticles'
import { thumbDownIcon, thumbUpIcon } from './icons'
import TransportBar from './TransportBar.vue'
import { usePlayback } from './usePlayback'
import { useWordHighlight } from './useWordHighlight'

// Readers try this logged out; Settings can still switch user for this visit.
useConfig().user.value = 'logged-out'

const route = useRoute()
const router = useRouter()
const { titleFromQuery, setWikiPageTitle } = useWikiPageTitleQuery()
/** In-article links set `?title=`; audio keeps playing while the reader browses. */
const article = computed(() => titleFromQuery.value ?? DEFAULT_ARTICLE)
const articleHasAudio = computed(() => hasAudio(article.value))

const playback = usePlayback()
const { status, active, rate, progress, buffered, chapter, time, sectionTitle } = playback
const highlight = useWordHighlight({ chapter, time, active })

const listenButton = ref<InstanceType<typeof CdxToggleButton> | null>(null)
const onboardingOpen = ref(false)
const requestAudioOpen = ref(false)
let onboardingShown = false

watch(article, () => {
  onboardingOpen.value = false
  requestAudioOpen.value = false
  highlight.detach()
})

function onParserReady(root: HTMLElement) {
  if (!articleHasAudio.value) return
  highlight.attach(root)
  if (!active.value && !onboardingShown) {
    onboardingShown = true
    onboardingOpen.value = true
  }
}

function onListenToggle(on: boolean) {
  onboardingOpen.value = false
  if (!articleHasAudio.value) {
    requestAudioOpen.value = true
    return
  }
  if (on) startListening()
  else playback.stop()
}

function startListening() {
  playback.start()
  highlight.follow()
}

function onTogglePlay() {
  playback.togglePlay()
  if (status.value !== 'paused') highlight.follow()
}

/** Section title in the transport bar: return to the word being read, from any article. */
function onShowReadingPosition() {
  if (articleHasAudio.value) {
    highlight.follow()
    return
  }
  // The highlight scrolls into view once the article renders and re-attaches.
  highlight.following.value = true
  setWikiPageTitle(DEFAULT_ARTICLE)
}

function onSkip(direction: 'previous' | 'next') {
  playback[direction]()
  highlight.follow()
}

function onSearchAudioArticles() {
  void router.push({
    path: `${route.path.replace(/\/$/, '')}/${SEARCH_ROUTE_SEGMENT}`,
    query: { ...preservedQueryFromLocationQuery(route.query), search: AUDIO_SEARCH_QUERY },
  })
}

/*
 * Timed prompts, once per visit, counted in seconds of actual playback
 * (pauses and loading don't count): after 5 seconds a toast says where the
 * audio comes from; after 30 the feedback notice asks how it's going. Either
 * thumb opens the free-text dialog.
 */
const ATTRIBUTION_AFTER_SECONDS = 5
const ATTRIBUTION_SHOWN_MS = 7000
const FEEDBACK_AFTER_SECONDS = 30
const attributionOpen = ref(false)
let attributionShown = false
const feedbackNoticeOpen = ref(false)
const feedbackDialogOpen = ref(false)
const feedbackSentiment = ref<'up' | 'down' | null>(null)
const feedbackText = ref('')
const feedbackThanksOpen = ref(false)

/*
 * When the question no longer fits beside the thumbs, flex-wrap drops the
 * thumbs to their own line; this notices that so the question can switch to
 * the tighter small line height for its wrapped lines.
 */
const feedbackBody = ref<HTMLElement | null>(null)
const feedbackStacked = ref(false)
watch(feedbackBody, (body, _, onCleanup) => {
  if (!body) return
  const [question, actions] = body.children as unknown as [HTMLElement, HTMLElement]
  const observer = new ResizeObserver(() => {
    feedbackStacked.value = actions.offsetTop > question.offsetTop
  })
  observer.observe(body)
  onCleanup(() => observer.disconnect())
})
let feedbackAsked = false
let listenedSeconds = 0
let listenTimer: ReturnType<typeof setInterval> | undefined

watch(status, (s) => {
  clearInterval(listenTimer)
  if (s === 'idle') {
    attributionOpen.value = false
    feedbackNoticeOpen.value = false
  }
  if (s !== 'playing' || feedbackAsked) return
  listenTimer = setInterval(() => {
    listenedSeconds++
    if (listenedSeconds >= ATTRIBUTION_AFTER_SECONDS && !attributionShown) {
      attributionShown = true
      attributionOpen.value = true
    }
    if (listenedSeconds < FEEDBACK_AFTER_SECONDS) return
    clearInterval(listenTimer)
    feedbackAsked = true
    attributionOpen.value = false
    feedbackNoticeOpen.value = true
  }, 1000)
})

onBeforeUnmount(() => clearInterval(listenTimer))

function onFeedbackSentiment(sentiment: 'up' | 'down') {
  feedbackSentiment.value = sentiment
  feedbackNoticeOpen.value = false
  feedbackDialogOpen.value = true
}

function onFeedbackSubmit() {
  // Prototype: nothing is sent anywhere.
  console.info('Audiobook feedback', {
    sentiment: feedbackSentiment.value,
    text: feedbackText.value,
  })
  feedbackDialogOpen.value = false
  feedbackText.value = ''
  feedbackThanksOpen.value = true
}

function onTryAudiobook() {
  onboardingOpen.value = false
  startListening()
}
</script>

<template>
  <MobileWrapper>
    <div class="immersion">
      <ChromeWrapper skin="mobile">
        <ArticleLive :article="article" @parser-ready="onParserReady">
          <template #mobile-tools>
            <CdxToggleButton
              ref="listenButton"
              class="immersion__listen"
              :model-value="active && articleHasAudio"
              quiet
              aria-label="Listen to this article"
              @update:model-value="onListenToggle"
            >
              <CdxIcon :icon="cdxIconVolumeUp" />
            </CdxToggleButton>
          </template>
        </ArticleLive>
      </ChromeWrapper>

      <TransportBar
        v-if="active"
        :status="status"
        :rate="rate"
        :progress="progress"
        :buffered="buffered"
        :section-title="sectionTitle"
        @show-reading-position="onShowReadingPosition"
        @toggle-play="onTogglePlay"
        @previous="onSkip('previous')"
        @next="onSkip('next')"
        @close="playback.stop"
        @update:rate="playback.setRate"
      >
        <template v-if="attributionOpen || feedbackNoticeOpen || feedbackThanksOpen" #above>
          <!--
            Toast-styled message rather than CdxToast: ArticleHeader mounts a
            CdxToastContainer, which takes every CdxToast and pins it to the
            viewport bottom, over the transport bar and wider than the column.
          -->
          <CdxMessage
            v-if="feedbackThanksOpen"
            class="immersion__thanks"
            type="success"
            fade-in
            auto-dismiss
            @auto-dismissed="feedbackThanksOpen = false"
          >
            Thank you for your feedback.
          </CdxMessage>
          <CdxMessage
            v-else-if="feedbackNoticeOpen"
            class="immersion__feedback"
            allow-user-dismiss
            fade-in
            @user-dismissed="feedbackNoticeOpen = false"
          >
            <div
              ref="feedbackBody"
              class="immersion__feedback-body"
              :class="{ 'immersion__feedback-body--stacked': feedbackStacked }"
            >
              <span class="immersion__feedback-question">Enjoying audiobook mode?</span>
              <span class="immersion__feedback-actions">
                <CdxButton weight="quiet" aria-label="Yes" @click="onFeedbackSentiment('up')">
                  <CdxIcon :icon="thumbUpIcon" />
                </CdxButton>
                <CdxButton weight="quiet" aria-label="No" @click="onFeedbackSentiment('down')">
                  <CdxIcon :icon="thumbDownIcon" />
                </CdxButton>
              </span>
            </div>
          </CdxMessage>
          <CdxMessage
            v-else
            class="immersion__toast"
            allow-user-dismiss
            fade-in
            :auto-dismiss="ATTRIBUTION_SHOWN_MS"
            @user-dismissed="attributionOpen = false"
            @auto-dismissed="attributionOpen = false"
          >
            Audio
            <a
              href="https://www.mediawiki.org/wiki/Readers/Listening_to_Wikipedia/Model"
              target="_blank"
              rel="noopener"
              >generated automatically</a
            >
            from the latest article version.
          </CdxMessage>
        </template>
      </TransportBar>

      <CdxDialog
        v-model:open="feedbackDialogOpen"
        class="immersion__feedback-dialog"
        title="What would make this more useful for you?"
        subtitle="Optional"
        use-close-button
        stacked-actions
        :primary-action="{ label: 'Submit', actionType: 'progressive' }"
        @primary="onFeedbackSubmit"
      >
        <CdxTextArea
          v-model="feedbackText"
          placeholder="Type your feedback here"
          aria-label="Your feedback"
        />
      </CdxDialog>

      <CdxPopover
        v-model:open="onboardingOpen"
        class="immersion__popover"
        :anchor="listenButton"
        placement="bottom-end"
        render-in-place
        title="🔊 Audiobook mode"
        use-close-button
        :primary-action="{ label: 'Try audiobook mode', actionType: 'progressive' }"
        @primary="onTryAudiobook"
      >
        Try our new audio reading experience. Listen to articles in the background so your curiosity
        can follow you anywhere.
      </CdxPopover>

      <CdxPopover
        v-model:open="requestAudioOpen"
        class="immersion__popover"
        :anchor="listenButton"
        placement="bottom-end"
        render-in-place
        title="Request audio"
        use-close-button
        :primary-action="{ label: 'Search for audio articles', actionType: 'progressive' }"
        @primary="onSearchAudioArticles"
      >
        The audio for this article isn’t available yet. Click below to find more Wikipedia articles
        with available audio.
      </CdxPopover>
    </div>
  </MobileWrapper>
</template>

<style>
/*
 * Unscoped: CdxPopover's panel doesn't carry the scope attribute.
 * `overflow-x: clip` makes the column the popover's clipping boundary (so
 * Codex's shift keeps it inside the column, not the viewport) without becoming
 * a scroll container, which would break the sticky transport bar.
 */
.immersion {
  position: relative;
  display: flex;
  flex: 1;
  flex-direction: column;
  overflow-x: clip;
}

.immersion__popover.cdx-popover {
  width: calc(100% - 2 * var(--spacing-100));
}

/* Codex sits the arrow's base on the popover border, leaving a seam; overlap it by 1px. */
.immersion__popover .cdx-popover__arrow {
  margin-top: var(--border-width-base);
}

/* Match the neighbouring Minerva toolbar icons; the pressed state stays Codex's. */
.immersion__listen.cdx-toggle-button--toggled-off .cdx-icon {
  color: var(--color-subtle);
}

/* Floating above the transport bar, so it needs lifting off the article. */
.immersion__feedback.cdx-message {
  box-shadow: var(--box-shadow-drop-medium);
}

/*
 * Thumbs sit right after the question. A longer question wraps against the
 * dismiss button (the message reserves room for it) and the thumbs move to a
 * line of their own below it.
 */
.immersion__feedback-body {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: var(--spacing-50);
}

.immersion__feedback-body--stacked .immersion__feedback-question {
  line-height: var(--line-height-small);
}

/*
 * Thumbs are Codex's medium icon-only buttons, the 32px target of the
 * message's own dismiss button. The negative margins keep them from
 * stretching the 26px text line and level them with the dismiss button.
 */
.immersion__feedback-actions {
  display: flex;
  gap: var(--spacing-25);
  margin-block: -4px -2px;
}

/* On their own line: first icon lines up with the question's first letter. */
.immersion__feedback-body--stacked .immersion__feedback-actions {
  margin-block: 0 calc(-1 * var(--spacing-25));
  margin-inline-start: -6px;
}

/* No status icon: the question and thumbs say enough. */
.immersion__feedback .cdx-message__icon,
.immersion__feedback .cdx-message__icon--vue {
  display: none;
}

.immersion__feedback .cdx-message__content {
  margin-left: 0;
}

/* Sized to the phone column (MobileWrapper's 412px) rather than the viewport. */
/* Codex's toast shadow (.cdx-toast__message). */
.immersion__thanks.cdx-message,
.immersion__toast.cdx-message {
  box-shadow:
    0 4px 8px 0 var(--box-shadow-color-alpha-base),
    0 0 16px 0 var(--box-shadow-color-alpha-base);
}

.immersion__feedback-dialog.cdx-dialog {
  max-width: calc(412px - 2 * var(--spacing-100));
}

/* The article word being spoken (spans added by alignWords.ts). */
.audio-word--current {
  background-color: var(--background-color-progressive-subtle);
}
</style>
