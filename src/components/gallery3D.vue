<template>
  <div class="slider-3d-wrapper">
    <!-- Intro blank section -->
    <div class="intro-section"></div>
    
    <!-- Main slider container -->
    <div ref="containerRef" class="slider-3d-container">
      <div class="slider-3d-viewport z-20">
      <div
        v-for="(item, index) in items"
        :key="item.id"
        class="slider-3d-slide"
        :class="{
          'slide-active': getSlideState(index) === 'active',
          'slide-entering': getSlideState(index) === 'entering',
          'slide-exiting': getSlideState(index) === 'exiting',
        }"
        :style="getSlideStyle(index)"
      >
        <div class="slide-content">
          <div class="slide-image-wrapper">
            <img
              v-if="item.type === 'image'"
              :src="item.src"
              :alt="item.alt || `Slide ${index + 1}`"
              class="slide-image"
            />
            <video
              v-else-if="item.type === 'video'"
              :src="item.src"
              class="slide-video"
              loop
              muted
              autoplay
              playsinline
            />
          </div>
          <div v-if="item.title || item.subtitle" class="slide-text">
            <h2 v-if="item.title" class="slide-title">{{ item.title }}</h2>
            <p v-if="item.subtitle" class="slide-subtitle">{{ item.subtitle }}</p>
          </div>
        </div>
        <div class="slide-shadow"></div>
      </div>
    </div>
    
    <!-- Text Animation Overlay -->
    <TextAnimate 
      :total-images="totalSlides"
      :slide-duration="slideDuration"
      :images-per-text="imagesPerText"
      :gallery-total-scroll-distance="totalScrollDistance"
      :gallery-animation-start-offset="introHeight"
      :gallery-trigger="containerRef"
    />
    
    <div class="slider-progress-indicator">
      <div
        class="progress-bar"
        :style="{ width: `${Math.min(100, (effectiveProgress / totalProgress) * 100)}%` }"
      ></div>
        </div>
    </div>
    
    <!-- Outro section with multi-phase scroll animation -->
    <div ref="outroSectionRef" class="outro-section">
      <!-- Initial square that expands -->
      <div ref="squareRef" class="outro-shape"></div>
      
      <!-- Text container inside white block -->
      <div class="outro-text-container">
        <div
          v-for="(line, index) in outroTextLines"
          :key="index"
          :ref="el => { if (el) outroTextLineRefs[index] = el }"
          class="outro-text-line"
          :class="{ 'outro-text-final': index === outroTextLines.length - 1 }"
        >
          {{ line }}
        </div>
      </div>
      
      <!-- Supporting paragraph text (right side) -->
      <div ref="paragraphRef" class="outro-paragraph">
        <p
          v-for="(para, index) in outroParagraphs"
          :key="index"
          :ref="el => { if (el) outroParaRefs[index] = el }"
          class="outro-para-line"
        >
          {{ para }}
        </p>
      </div>
    </div>
    </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, nextTick } from 'vue';
import { gsap } from 'gsap';
import { ScrollTrigger } from 'gsap/ScrollTrigger';
import TextAnimate from '@/components/TextAnimate.vue';

const props = defineProps({
  items: {
    type: Array,
    default: () => [
    {
        id: 1,
        type: 'image',
        src: 'https://picsum.photos/1200/800?random=1',
        alt: 'Slide 1',
        title: '1 GENEROUS BRANDING',
        subtitle: '#A24D-0009/34',
        yOffset: 0, // Vertical offset in pixels (optional)
        order: 1,
    },
    {
        id: 2,
        type: 'image',
        src: 'https://picsum.photos/1200/800?random=2',
        alt: 'Slide 2',
        title: '2 VANGUART',
        subtitle: '#Y15T-0008/34',
        yOffset: -150, // Offset upward
        order: 1,
    },
    {
        id: 3,
        type: 'image',
        src: 'https://picsum.photos/1200/800?random=3',
        alt: 'Slide 3',
        title: '3 LA MARQUE AU COEUR',
        subtitle: 'Brand Identity',
        yOffset: 100, // Offset downward
        order: 1,
    },
    {
        id: 4,
        type: 'image',
        src: 'https://picsum.photos/1200/800?random=4',
        alt: 'Slide 4',
        title: '4 EXPLORATION',
        subtitle: 'Creative Studio',
        yOffset: -200, // Offset upward
        order: 1,
    },
    {
        id: 5,
        type: 'image',
        src: 'https://picsum.photos/1200/800?random=5',
        alt: 'Slide 5',
        title: '5 MODERN DESIGN',
        subtitle: 'Portfolio',
        yOffset: 150, // Offset downward
        order: 1,
      },
      {
        id: 6,
        type: 'image',
        src: 'https://picsum.photos/1200/800?random=6',
        alt: 'Slide 6',
        title: '6 CREATIVE VISUALS',
        subtitle: 'Creative Studio',
        yOffset: -200, // Offset upward
        order: 2,
      },
      {
        id: 7,
        type: 'image',
        src: 'https://picsum.photos/1200/800?random=7',
        alt: 'Slide 7',
        title: '7 INNOVATIVE SOLUTIONS',
        subtitle: 'Creative Studio',
        yOffset: 100, // Offset downward
        order: 2,
      },
      {
        id: 8,
        type: 'image',
        src: 'https://picsum.photos/1200/800?random=8',
        alt: 'Slide 8',
        title: '8 TECHNOLOGY DRIVEN',
        subtitle: 'Creative Studio',
        yOffset: -200, // Offset upward
        order: 2,
      },
      {
        id: 9,
        type: 'image',
        src: 'https://picsum.photos/1200/800?random=9',
        alt: 'Slide 9',
        title: '9 CREATIVE VISUALS',
        subtitle: 'Creative Studio',
        yOffset: 100, // Offset downward
        order: 2,
      },
      {
        id: 10,
        type: 'image',
        src: 'https://picsum.photos/1200/800?random=10',
        alt: 'Slide 10',
        title: '10 INNOVATIVE SOLUTIONS',
        subtitle: 'Creative Studio',
        yOffset: -200, // Offset upward
        order: 2,
      },
      {
        id: 11,
        type: 'image',
        src: 'https://picsum.photos/1200/800?random=11',
        alt: 'Slide 11',
        title: '11 CREATIVE VISUALS',
        subtitle: 'Creative Studio',
        yOffset: 100, // Offset downward
        order: 3,
      },
      {
        id: 12,
        type: 'image',
        src: 'https://picsum.photos/1200/800?random=12',
        alt: 'Slide 12',
        title: '12 CREATIVE VISUALS',
        subtitle: 'Creative Studio',
        yOffset: -200, // Offset upward
        order: 3,
      },
      {
        id: 13,
        type: 'image',
        src: 'https://picsum.photos/1200/800?random=13',
        alt: 'Slide 13',
        title: '13 CREATIVE VISUALS',
        subtitle: 'Creative Studio',
        yOffset: 100, // Offset downward
        order: 3,
      },
      {
        id: 14,
        type: 'image',
        src: 'https://picsum.photos/1200/800?random=14',
        alt: 'Slide 14',
        title: '14 CREATIVE VISUALS',
        subtitle: 'Creative Studio',
        yOffset: -200, // Offset upward
        order: 3,
      },
      {
        id: 15,
        type: 'image',
        src: 'https://picsum.photos/1200/800?random=15',
        alt: 'Slide 15',
        title: '15 CREATIVE VISUALS',
        subtitle: 'Creative Studio',
        yOffset: 100, // Offset downward
        order: 3,
      }
    ]
  },
  slideDuration: {
    type: Number,
    default: 1, // Duration per slide in scroll progress
  },
  // Text animation configuration
  imagesPerText: {
    type: Number,
    default: null, // If null, will be calculated as totalImages / 3 (default 3 texts)
  },
});

gsap.registerPlugin(ScrollTrigger);

const containerRef = ref(null);
const scrollTriggerInstance = ref(null);

// Outro section refs
const outroSectionRef = ref(null);
const squareRef = ref(null);
const outroTextLineRefs = ref([]);
const outroParaRefs = ref([]);
const paragraphRef = ref(null);
const outroScrollTriggerInstance = ref(null);

// Momentum/inertia tracking for smooth scroll-end animation
const lastScrollProgress = ref(0);
const lastScrollTime = ref(0); // Timestamp for velocity calculation
const scrollVelocity = ref(0); // Scroll velocity in progress units per second
const momentumOffset = ref(0); // Active momentum offset in progress units (kept for reference)
const momentumAnimation = ref(null);
const scrollStopTimeout = ref(null);

// Interpolated position tracking for smooth follow-lag effect
const targetProgress = ref(0); // Target scroll position (direct from ScrollTrigger)
const smoothedProgress = ref(0); // Smoothed position that gradually catches up
const lerpFactor = 0.08; // Interpolation factor (lower = more lag)
const animationFrameId = ref(null);

const totalSlides = computed(() => props.items.length);
const totalProgress = computed(() => totalSlides.value * props.slideDuration);

// Calculate images per text if not provided (default: 3 texts)
const imagesPerText = computed(() => {
  if (props.imagesPerText !== null) {
    return props.imagesPerText;
  }
  // Default: assume 3 texts, so divide by 3
  return Math.floor(totalSlides.value / 3);
});

// Outro text lines
const outroTextLines = computed(() => [
  'CONTINUOUS INNOVATION',
  'CONTINUOUS INNOVATION',
  'CONTINUOUS INNOVATION',
  'CONTINUOUS INNOVATION',
  'CONTINUOUS INNOVATION',
  'CONTINUOUS INNOVATION',
]);

// Outro paragraph text
const outroParagraphs = computed(() => [
  'We never stop evolving. With a dedicated R&D team, we adapt our products to market needs, explore new storytelling technologies, and push the boundaries of what\'s possible.',
  'Our strength comes from 150+ experts worldwide: designers, architects, CG artists, interactive developers, AI engineers and software specialists working seamlessly across five offices in four countries, different time zones, one mission: deliver the best service and the best product—every single time.'
]);

// Intro and outro section heights (in viewport heights)
const introHeight = 1; // 1 viewport height
const outroHeight = 1; // 1 viewport height

// Total scroll distance includes intro, animation, and outro
const totalScrollDistance = computed(() => {
  return introHeight + totalProgress.value + outroHeight;
});

// Animation starts after intro section
const animationStartOffset = computed(() => introHeight);

// Calculate effective animation progress (subtract intro offset)
// Uses smoothedProgress for interpolated follow-lag effect
const effectiveProgress = computed(() => {
  // Use smoothed progress for smooth interpolation effect
  const progress = smoothedProgress.value;
  // If before intro ends, return 0 (no animation)
  if (progress < animationStartOffset.value) {
    return 0;
  }
  // If after animation ends (entered outro), cap at totalProgress
  if (progress >= animationStartOffset.value + totalProgress.value) {
    return totalProgress.value;
  }
  // Return progress minus intro offset
  return progress - animationStartOffset.value;
});

// Calculate which slide is currently active based on scroll progress
const getCurrentSlideIndex = computed(() => {
  const progress = effectiveProgress.value;
  // If progress is 0 or negative, no slides visible yet
  if (progress <= 0) {
    return -1;
  }
  // If progress exceeds total, all slides passed
  if (progress >= totalProgress.value) {
    return totalSlides.value;
  }
  return Math.min(
    Math.floor(progress / props.slideDuration),
    totalSlides.value - 1,
  );
});


// Calculate the local progress within the current slide (0 to 1)
const getLocalProgress = computed(() => {
  const progress = effectiveProgress.value;
  // If before or after animation, return 0 or 1
  if (progress <= 0) {
    return 0;
  }
  if (progress >= totalProgress.value) {
    return 1;
  }
  return (progress % props.slideDuration) / props.slideDuration;
});

// Get slide state: 'active', 'entering', 'exiting', or 'hidden'
// Only two slides visible at once: one entering and one exiting
const getSlideState = (index) => {
  const current = getCurrentSlideIndex.value;
  const localProgress = getLocalProgress.value;
  const effective = effectiveProgress.value;

  // If before animation starts or after it ends, hide all slides
  if (effective <= 0 || effective >= totalProgress.value) {
    return 'hidden';
  }

  // Active slide: transitions from entering to exiting as it moves
  if (index === current && current >= 0 && current < totalSlides.value) {
    // At the start, it's entering; in the middle it's active; at the end it starts exiting
    if (localProgress < 0.3) {
      return 'entering'; // Still entering/centering
    } else if (localProgress > 0.7) {
      return 'exiting'; // Starting to exit
    }
    return 'active'; // Centered and active
  }

  // Next slide (entering from off-screen right)
  if (index === current + 1 && current >= 0 && current < totalSlides.value - 1) {
    // Show when current slide is in the second half (so next slide can enter gradually)
    // This allows smooth entry from completely off-screen
    if (localProgress > 0.5) {
      return 'entering';
    }
    return 'hidden';
  }

  // Previous slide (exiting to off-screen left)
  if (index === current - 1 && current > 0 && current <= totalSlides.value) {
    // Show when current slide is in the first half (so previous slide can exit gradually)
    // This allows smooth exit to completely off-screen
    if (localProgress < 0.5) {
      return 'exiting';
    }
    return 'hidden';
  }

  // All other slides are hidden
  return 'hidden';
};

// Easing function to slow down motion at center (scroll-based timing curve)
// Creates a natural "linger" effect where images slow down in the center region
// Fast at edges → slow at center (40-60% of motion path) → fast at edges
const applyCenterSlowdown = (rawProgress) => {
  // rawProgress: 1.0 (right) → 0 (center) → -1.0 (left)
  // We want to slow down between progress 0.4 to -0.4 (center region, roughly 40-60% of path)
  // Normalize to 0-1 range: 1.0 → 0, 0 → 0.5, -1.0 → 1.0
  const normalizedProgress = (rawProgress + 1.0) / 2.0; // 0 to 1
  
  // Define center region: 40-60% of motion path (30-70% of normalized progress)
  const centerStart = 0.3; // Where slowdown begins
  const centerEnd = 0.7; // Where slowdown ends
  const centerWidth = centerEnd - centerStart; // 0.4 (40% of path)
  const slowdownFactor = 0.4; // How much slower in center (40% speed = 2.5x slower)
  
  // Calculate where center phase ends after slowdown
  const centerPhaseEnd = centerStart + (centerWidth * slowdownFactor); // 0.3 + (0.4 * 0.4) = 0.46
  
  let easedProgress;
  
  if (normalizedProgress <= centerStart) {
    // Entry phase: fast motion (0% to 30%)
    // Linear mapping for fast entry
    easedProgress = normalizedProgress; // Linear, fast
  } else if (normalizedProgress >= centerEnd) {
    // Exit phase: fast motion (70% to 100%)
    // Map from centerPhaseEnd to 1.0 with fast linear motion
    const exitProgress = (normalizedProgress - centerEnd) / (1.0 - centerEnd); // 0 to 1
    easedProgress = centerPhaseEnd + (exitProgress * (1.0 - centerPhaseEnd)); // Linear, fast
  } else {
    // Center phase: slow motion (30% to 70%, i.e., 40-60% of total path)
    // Apply significant slowdown in center region using smooth easing
    const centerT = (normalizedProgress - centerStart) / centerWidth; // 0 to 1 within center
    // Use cubic curve for smooth slowdown
    const slowedT = centerT * centerT * centerT * slowdownFactor;
    easedProgress = centerStart + (slowedT * centerWidth);
  }
  
  // Map back to original -1.0 to 1.0 range
  return (easedProgress * 2.0) - 1.0;
};

// Calculate progress value for a specific slide
// Extended range: 1.0 (completely off-screen right) → 0 (center) → -1.0 (completely off-screen left)
// This allows slides to enter/exit gradually from completely outside the screen
const getSlideProgress = (index) => {
  const current = getCurrentSlideIndex.value;
  const localProgress = getLocalProgress.value;
  const effective = effectiveProgress.value;

  // If before or after animation, hide all slides
  if (effective <= 0 || effective >= totalProgress.value || current < 0 || current >= totalSlides.value) {
    return 1.5; // Off-screen
  }

  // Active slide: transitions from entering (1.0) to center (0) to exiting (-1.0)
  if (index === current) {
    // Map localProgress 0-1 to progress 1.0 → 0 → -1.0
    // When localProgress is 0: slide is entering from right (progress = 1.0)
    // When localProgress is 0.5: slide is centered (progress = 0)
    // When localProgress is 1: slide is exiting to left (progress = -1.0)
    const rawProgress = 1.0 - localProgress * 2; // Linear interpolation: 1.0 → -1.0
    // Apply center slowdown effect for natural "linger" at center
    let easedProgress = applyCenterSlowdown(rawProgress);
    
    // Momentum is now handled through the interpolated follow-lag system
    // (momentum applied to targetProgress → smoothedProgress catches up via lerp)
    // No direct offset needed here
    
    return easedProgress;
  }

  // Next slide: enters gradually from completely off-screen right
  if (index === current + 1) {
    // Next slide starts appearing when current slide is in second half
    if (localProgress > 0.5) {
      // Slide enters gradually from completely off-screen
      // Map entryProgress 0-1 to progress 1.5 → 1.0 (off-screen to visible edge)
      const entryProgress = (localProgress - 0.5) / 0.5; // 0 to 1
      // Start at 1.5 (completely off-screen) and move to 1.0 (visible edge)
      return 1.5 - entryProgress * 0.5; // 1.5 to 1.0
    }
    return 1.5; // Completely off-screen, hidden
  }

  // Previous slide: exits gradually to completely off-screen left
  if (index === current - 1) {
    // Previous slide is exiting when current slide is in first half
    if (localProgress < 0.5) {
      // Slide exits gradually to completely off-screen
      // Map localProgress 0-0.5 to progress -1.0 → -1.5 (visible edge to off-screen)
      const exitProgress = localProgress / 0.5; // 0 to 1
      // Start at -1.0 (visible edge) and move to -1.5 (completely off-screen)
      return -1.0 - exitProgress * 0.5; // -1.0 to -1.5
    }
    return -1.5; // Completely off-screen, hidden
  }

  // All other slides are hidden
  return 1.5;
};

// Get CSS style for slide based on progress
const getSlideStyle = (index) => {
  const progress = getSlideProgress(index);
  const state = getSlideState(index);

  if (state === 'hidden') {
    return {
      opacity: '0',
      pointerEvents: 'none',
      visibility: 'hidden',
      zIndex: '0',
      transform: 'translate3d(200vw, 0, -1000px) rotateY(-20deg)',
    };
  }

  // Map progress to X position (horizontal movement along curved surface)
  // progress range: 1.5 (off-screen right) → 1.0 (visible right) → 0 (center) → -1.0 (visible left) → -1.5 (off-screen left)
  
  // Horizontal position: slides move horizontally across screen
  // Center is 0, positive is right, negative is left
  // Allow progress beyond ±1.0 so slides can be completely off-screen
  const translateX = progress * 50; // 50vw per unit of progress (allows off-screen positioning)
  
  // Vertical offset: custom Y-offset per image for visual variety
  // Each image can travel along a slightly different horizontal line
  // Get yOffset from item data (defaults to 0 if not specified)
  const item = props.items[index];
  const customYOffset = item?.yOffset || 0; // Custom Y offset in pixels
  const translateY = customYOffset; // Apply custom Y offset for horizontal line variation
  
  // Rotation corresponds to X position on curved surface
  // Rotation smoothly transitions even when off-screen for natural entry/exit
  // When far right (progress = 1.5): rotateY(-30deg) (entering from off-screen)
  // When visible right (progress = 1.0): rotateY(-20deg) (angled inward, entering)
  // When center (progress = 0): rotateY(0deg) (flat, facing viewer)
  // When visible left (progress = -1.0): rotateY(20deg) (angled outward, exiting)
  // When far left (progress = -1.5): rotateY(30deg) (exiting to off-screen)
  // Clamp rotation to reasonable limits for smooth curve
  const rotationProgress = Math.max(-1.5, Math.min(1.5, progress));
  const rotationY = -rotationProgress * 20; // -30deg to +30deg based on position
  
  // Depth for curved concave surface: slides follow a horizontal curve
  // Clamp progress for depth calculation (depth only applies when visible)
  // Center is closest (translateZ = 0), edges are further back
  // Using quadratic function to create smooth concave curve
  const curveDepth = 300; // Maximum depth of curve from center
  const progressForDepth = Math.max(-1.0, Math.min(1.0, progress));
  const translateZ = -(curveDepth * progressForDepth * progressForDepth); // Quadratic: z = -curveDepth * progress²

  // Scale adjustment for concave curved screen effect
  // On a concave surface: edges appear closer (larger), center appears farther (smaller)
  // The scaling follows the image's X position smoothly and symmetrically
  // At edges (progress = ±1.0): scale = 1.0 (largest, closer to viewer)
  // At center (progress = 0): scale = 1.0 - scaleReduction (smallest, farther from viewer)
  // Using quadratic function for smooth transition
  const scaleReduction = 0.25; // How much smaller the image becomes at center (25%)
  const progressForScale = Math.max(-1.0, Math.min(1.0, progress));
  // Scale = 1.0 - scaleReduction + (scaleReduction * progress²)
  // This gives: center (0) = 1.0 - 0.25 = 0.75, edges (±1.0) = 1.0
  const scale = 1.0 - scaleReduction + (scaleReduction * progressForScale * progressForScale);

  // Calculate viewport-relative translations for responsive transforms
  const translateXvw = translateX; // Already in vw units
  // translateY is in pixels (from yOffset), not vh units

  return {
    '--progress': progress,
    '--rotation-y': `${rotationY}deg`,
    '--scale': scale,
    transform: `translate3d(${translateXvw}vw, ${translateY}px, ${translateZ}px) 
                rotateY(${rotationY}deg) 
                scale(${scale})`,
    opacity: '1', // Always fully opaque
    visibility: 'visible',
    zIndex: state === 'active' ? '10' : state === 'entering' ? '9' : '8',
  };
};

onMounted(async () => {
  if (!containerRef.value) return;

  // Create ScrollTrigger with momentum tracking and intro/outro sections
  scrollTriggerInstance.value = ScrollTrigger.create({
    trigger: containerRef.value,
    start: 'top top',
    // Total scroll distance includes intro, animation, and outro
    end: () => `+=${window.innerHeight * totalScrollDistance.value}`,
    pin: true,
    scrub: 1,
    onUpdate: (self) => {
      // Calculate scroll progress over entire range (0 to totalScrollDistance)
      const rawProgress = self.progress * totalScrollDistance.value;
      
      // Update scroll progress (used for momentum tracking)
      const newProgress = rawProgress;
      
      // Calculate scroll velocity (direction and speed)
      // Use time-based velocity for accurate momentum calculation
      const currentTime = Date.now();
      const timeDelta = lastScrollTime.value > 0 
        ? (currentTime - lastScrollTime.value) / 1000 // Convert to seconds
        : 0.016; // Approximate frame time for first frame
      const progressDelta = newProgress - lastScrollProgress.value;
      
      if (timeDelta > 0) {
        scrollVelocity.value = progressDelta / timeDelta; // Velocity in progress units per second
      }
      
      lastScrollProgress.value = newProgress;
      lastScrollTime.value = currentTime;
      
      // Update target progress (this is what smoothedProgress will catch up to)
      targetProgress.value = newProgress;
      
      // Cancel any active momentum when scrolling resumes
      if (momentumAnimation.value && Math.abs(progressDelta) > 0.0001) {
        momentumAnimation.value.kill();
        momentumAnimation.value = null;
        momentumOffset.value = 0;
      }
      
      // Clear existing timeout
      if (scrollStopTimeout.value) {
        clearTimeout(scrollStopTimeout.value);
      }
      
      // Detect scroll stop (after 50ms of no scroll updates)
      // Only apply momentum if we're in the animation phase
      if (effectiveProgress.value > 0 && effectiveProgress.value < totalProgress.value) {
        scrollStopTimeout.value = setTimeout(() => {
          onScrollStop();
        }, 50);
      }
      
      // Update background text animation and curvature on scroll
      updateBackgroundTextAnimation();
    },
  });
  
  // Initialize smoothed progress to match target
  smoothedProgress.value = targetProgress.value;
  
  // Continuous interpolation loop for smooth follow-lag effect
  const updateSmoothedProgress = () => {
    // Interpolate smoothed progress toward target progress
    const current = smoothedProgress.value;
    const target = targetProgress.value;
    const difference = target - current;
    
    // Apply lerp interpolation: current += (target - current) * lerpFactor
    smoothedProgress.value += difference * lerpFactor;
    
    // Continue animation loop
    animationFrameId.value = requestAnimationFrame(updateSmoothedProgress);
  };
  
  // Start the interpolation loop
  animationFrameId.value = requestAnimationFrame(updateSmoothedProgress);

  // Setup outro section animations
  setupOutroAnimations();

  // Initial setup of background text curvature
  // Wait for next tick to ensure DOM is ready
  await nextTick();
  setTimeout(() => {
    updateBackgroundTextAnimation();
  }, 100);
  
  // Update curvature on window resize
  window.addEventListener('resize', updateBackgroundTextAnimation);
});

// Setup outro section multi-phase scroll animations
const setupOutroAnimations = async () => {
  if (!outroSectionRef.value) return;

  // Wait for next tick to ensure all refs are populated
  await nextTick();
  
  if (!squareRef.value) {
    return;
  }

  // Create a timeline with ScrollTrigger that pins the section
  const tl = gsap.timeline({
    scrollTrigger: {
      trigger: outroSectionRef.value,
      start: 'top top',
      end: '+=1200vh', // 12 viewport heights of scroll - slower animation
      scrub: 1,
      pin: true,
      anticipatePin: 1,
    },
  });

  // Initial state: Square appears (0-5%)
  tl.fromTo(
    squareRef.value,
    {
      scale: 0,
      opacity: 0,
    },
    {
      scale: 1,
      opacity: 1,
      duration: 0.05,
      ease: 'power2.out',
    },
    0
  );

  // Phase 1 (5-25%): Vertical expansion - square grows vertically into tall rectangle
  // Center-anchored expansion (grows up and down from center)
  tl.to(
    squareRef.value,
    {
      height: '50vh',
      width: '4px',
      duration: 0.2,
      ease: 'power2.inOut',
      transform: 'translate(0%, 0%)', // Keep centered during vertical expansion
    },
    0.05
  );

  // Phase 2 (25-45%): Horizontal expansion to the left
  // The rectangle expands horizontally and shifts to fill left half
  tl.to(
    squareRef.value,
    {
      width: '50%',
      height: '50vh',
      bottom: '0%',
      left: '0%',
      transform: 'translate(0%, 0%)', // Shift to top-left corner
      duration: 0.2,
      ease: 'power2.inOut',
    },
    0.25
  );

  // Phase 3 (45-85%): Text reveal inside white block
  // Text lines appear sequentially with increasing opacity
  outroTextLineRefs.value.forEach((lineEl, index) => {
    if (!lineEl) return;
    const isLastLine = index === outroTextLines.value.length - 1;
    
    // Each line appears sequentially
    const startProgress = 0.45 + (index * 0.065); // Gradual spacing
    const opacityTarget = isLastLine ? 0.6 : Math.min(0.15 + (index * 0.1), 0.5);
    
    tl.fromTo(
      lineEl,
      {
        opacity: 0,
        y: 30,
      },
      {
        opacity: opacityTarget,
        y: 0,
        duration: 0.05,
        ease: 'power2.out',
      },
      startProgress
    );
  });

  // Final text line becomes bold black (80-85%)
  const lastLine = outroTextLineRefs.value[outroTextLines.value.length - 1];
  if (lastLine) {
    tl.to(
      lastLine,
      {
        opacity: 1,
        color: '#000',
        fontWeight: 700,
        duration: 0.05,
        ease: 'power2.in',
      },
      0.8
    );
  }

  // Phase 4 (85-100%): Paragraph text appears in dark area (right side) with waterfall motion
  outroParaRefs.value.forEach((paraEl, index) => {
    if (!paraEl) return;
    
    // Each paragraph appears sequentially from top to bottom
    const startProgress = 0.85 + (index * 0.07);
    
    tl.fromTo(
      paraEl,
      {
        opacity: 0,
        y: -50,
      },
      {
        opacity: 1,
        y: 0,
        duration: 0.07,
        ease: 'power2.out',
      },
      startProgress
    );
  });

  outroScrollTriggerInstance.value = tl.scrollTrigger;
};

// Handle scroll stop - apply momentum/inertia effect with velocity-based deceleration
const onScrollStop = () => {
  // Only apply momentum if we're in the animation phase
  const effective = effectiveProgress.value;
  if (effective <= 0 || effective >= totalProgress.value) {
    return; // Not in animation phase
  }
  
  // Get scroll velocity (in progress units per second)
  // Use ScrollTrigger's getVelocity if available, otherwise use calculated velocity
  let velocity = 0;
  if (scrollTriggerInstance.value && typeof scrollTriggerInstance.value.getVelocity === 'function') {
    // Get velocity from ScrollTrigger (returns pixels per second)
    // Convert to progress units per second
    const scrollVelocityPx = scrollTriggerInstance.value.getVelocity();
    const scrollDistance = window.innerHeight * totalScrollDistance.value;
    velocity = (scrollVelocityPx / scrollDistance) * totalProgress.value; // Convert to progress units
  } else {
    // Fallback: use calculated velocity
    velocity = scrollVelocity.value;
  }
  
  // Only apply momentum if there was significant velocity
  if (Math.abs(velocity) < 0.01) {
    return; // No significant velocity
  }
  
  // Calculate momentum distance based on velocity
  // Higher velocity = more momentum distance (20-40px equivalent)
  // Velocity is in progress units per second
  // Convert to progress offset: velocity * duration * factor
  const momentumDuration = 1.0; // 1 second deceleration
  const momentumFactor = 0.3; // Damping factor (30% of velocity)
  const initialMomentum = velocity * momentumFactor * momentumDuration;
  
  // Clamp momentum to reasonable limits (equivalent to ~20-40px movement)
  // Maximum momentum: ~0.04-0.08 progress units (roughly 2-4% of slide duration)
  const maxMomentum = 0.08; // Maximum momentum offset in progress units
  const clampedMomentum = Math.max(-maxMomentum, Math.min(maxMomentum, initialMomentum));
  
  if (Math.abs(clampedMomentum) < 0.001) {
    return; // Momentum too small to notice
  }
  
  // Apply momentum offset to target progress for smooth blending
  // This allows the momentum to blend seamlessly with scroll motion
  targetProgress.value += clampedMomentum;
  
  // Animate momentum decay over ~1 second with natural friction
  // The smoothed progress will gradually catch up to the new target
  // Create a proxy object for GSAP to animate
  const momentumProxy = { value: clampedMomentum };
  momentumAnimation.value = gsap.to(momentumProxy, {
    value: 0,
    duration: momentumDuration,
    ease: 'power3.out', // Strong deceleration curve for natural feel
    onUpdate: function() {
      // Continuously update target progress as momentum decays
      const currentMomentum = momentumProxy.value;
      targetProgress.value = lastScrollProgress.value + currentMomentum;
    },
    onComplete: () => {
      // Reset to final scroll position when momentum completes
      targetProgress.value = lastScrollProgress.value;
      momentumAnimation.value = null;
    },
  });
};

// Update background text animation
// Called on scroll to trigger reactive updates
// The actual styling is handled reactively by getCharStyle
const updateBackgroundTextAnimation = () => {
  // This function triggers reactive updates by accessing computed properties
  // Vue's reactivity system will call getCharStyle for each character
  // No direct DOM manipulation needed - Vue handles it reactively
};


onUnmounted(() => {
  // Cancel animation frame loop
  if (animationFrameId.value) {
    cancelAnimationFrame(animationFrameId.value);
    animationFrameId.value = null;
  }
  
  // Remove resize listener
  window.removeEventListener('resize', updateBackgroundTextAnimation);
  
  if (scrollStopTimeout.value) {
    clearTimeout(scrollStopTimeout.value);
  }
  if (momentumAnimation.value) {
    momentumAnimation.value.kill();
  }
  if (scrollTriggerInstance.value) {
    scrollTriggerInstance.value.kill();
  }
  if (outroScrollTriggerInstance.value) {
    outroScrollTriggerInstance.value.kill();
  }
});
</script>

<style scoped>
.slider-3d-wrapper {
  position: relative;
}

/* Intro blank section */
.intro-section {
  width: 100%;
  height: 100vh;
  background: #000;
  position: relative;
}

/* Outro section with multi-phase scroll animation */
.outro-section {
  width: 100%;
  height: 100vh;
  background: #000;
  position: relative;
  overflow: hidden;

}

/* Shape that expands from square to tall rectangle to wide block */
.outro-shape {
  position: absolute;
  bottom: 0%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 4px;
  height: 4px;
  background: #fff;
  opacity: 0;
  will-change: transform, width, height, left, top, opacity;
  transform-origin: center center;
}

/* Text container inside white block */
.outro-text-container {
  position: absolute;
  top: 50%;
  left: 25%;
  transform: translate(-50%, -50%);
  z-index: 10;
  width: 45%;
  padding: 4rem 3rem;
  pointer-events: none;
}

.outro-text-line {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  font-size: clamp(2rem, 6vw, 5rem);
  font-weight: 300;
  line-height: 1.1;
  letter-spacing: -0.02em;
  color: rgba(0, 0, 0, 0.2);
  margin: 0;
  opacity: 0;
  text-transform: uppercase;
  will-change: opacity, transform, color, font-weight;
  text-align: left;
}

.outro-text-line.outro-text-final {
  margin-bottom: 0;
}

/* Supporting paragraph (right side) */
.outro-paragraph {
  position: absolute;
  bottom: 0%;
  right: 0;
  width: 45%;
  padding: 3rem;
  z-index: 10;
  pointer-events: none;
}

.outro-para-line {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  font-size: clamp(0.875rem, 1.2vw, 1rem);
  font-weight: 400;
  line-height: 1.8;
  letter-spacing: 0.02em;
  color: rgba(255, 255, 255, 0.7);
  margin: 0 0 1.5rem 0;
  text-align: left;
  opacity: 0;
  will-change: opacity, transform;
}

.outro-para-line:last-child {
  margin-bottom: 0;
}

/* Responsive adjustments */
@media (max-width: 768px) {
  .outro-shape {
    width: 3px;
    height: 3px;
  }

  .outro-text-container {
    left: 30%;
    width: 55%;
    padding: 2rem 1.5rem;
  }

  .outro-paragraph {
    width: 40%;
    padding: 2rem 1.5rem;
  }
}

/* Background text with concave curvature effect */
.background-text-layer {
  position: absolute;
  top: 50%;
  left: 0;
  z-index: 10;
  perspective: 800px;
  transform-style: preserve-3d;
  width: 100%;
}

.background-text-line {
  font-size: 270px;
  line-height: 1;
  overflow: hidden;
  font-weight: bold;
  color: rgba(194, 194, 194, 0.692);
  transform-style: preserve-3d;
  white-space: nowrap;
  margin-top: -50px;
  padding: 50px 0 0 0; /* Add padding to allow for transforms without cropping */
}

.text-char {
  display: inline-block;
  transform-style: preserve-3d;
  transform-origin: center center;
  will-change: transform;
}

.slider-3d-container {
  width: 100%;
  height: 100vh;
  position: relative;
  background: #000;
  overflow: hidden;
  background-image: 
    radial-gradient(circle, rgba(255, 255, 255, 0.4) 1px, transparent 1px);
  background-size: 14px 14px;
  background-position: 0 0;
  z-index: 20;
}

.slider-3d-viewport {
  width: 100%;
  height: 100%;
  position: relative;
  perspective: 2000px;
  perspective-origin: center center;
}

.slider-3d-slide {
  position: absolute;
  top: 50%;
  left: 50%;
  width: 55vw;
  max-width: 700px;
  height: 60vh;
  max-height: 500px;
  margin-left: -27.5vw;
  margin-top: -30vh;
  transform-style: preserve-3d;
  transform-origin: center center;
  will-change: transform;
}

.slide-content {
  width: 100%;
  height: 100%;
  position: relative;
  background: #1a1a1a;
  border-radius: 2px;
  overflow: hidden;
  box-shadow: 
    0 20px 60px rgba(0, 0, 0, 0.8),
    0 0 40px rgba(0, 0, 0, 0.5),
    inset 0 0 20px rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(1px);
}

.slide-image-wrapper {
    width: 100%;
    height: 100%;
  position: relative;
  overflow: hidden;
}

.slide-image,
.slide-video {
    width: 100%;
    height: 100%;
    object-fit: cover;
  display: block;
  filter: brightness(0.95) contrast(1.05);
}

.slide-text {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  padding: 2rem;
  background: linear-gradient(
    to top,
    rgba(0, 0, 0, 0.9) 0%,
    rgba(0, 0, 0, 0.7) 50%,
    transparent 100%
  );
  pointer-events: none;
}

.slide-title {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  font-size: clamp(1.5rem, 3vw, 2.5rem);
  font-weight: 700;
  letter-spacing: -0.02em;
  color: #fff;
  margin: 0 0 0.5rem 0;
  text-transform: uppercase;
  text-shadow: 0 2px 10px rgba(0, 0, 0, 0.5);
}

.slide-subtitle {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  font-size: clamp(0.875rem, 1.5vw, 1.125rem);
  font-weight: 400;
  letter-spacing: 0.05em;
  color: rgba(255, 255, 255, 0.8);
  margin: 0;
  text-shadow: 0 1px 5px rgba(0, 0, 0, 0.5);
}

.slide-shadow {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  background: radial-gradient(
    ellipse at center,
    transparent 0%,
    transparent 60%,
    rgba(0, 0, 0, 0.3) 100%
  );
  opacity: 1;
}

/* Progress indicator */
.slider-progress-indicator {
  position: absolute;
  bottom: 2rem;
  left: 50%;
  transform: translateX(-50%);
  width: 200px;
  height: 2px;
  background: rgba(255, 255, 255, 0.2);
  border-radius: 1px;
  overflow: hidden;
  z-index: 100;
}

.progress-bar {
  height: 100%;
  background: #fff;
  transition: width 0.1s linear;
  box-shadow: 0 0 10px rgba(255, 255, 255, 0.5);
}

/* Smooth scroll-driven transitions - no CSS transitions needed */

/* Responsive adjustments */
@media (max-width: 768px) {
  .slider-3d-slide {
    width: 85vw;
    height: 60vh;
    margin-left: -42.5vw;
    margin-top: -30vh;
  }

  .slide-text {
    padding: 1.5rem;
  }
}

/* Enhanced lighting effect */
.slide-content::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(
    135deg,
    rgba(255, 255, 255, 0.1) 0%,
    transparent 50%,
    rgba(0, 0, 0, 0.3) 100%
  );
  pointer-events: none;
  opacity: 1;
  z-index: 1;
}

.slide-image-wrapper {
  z-index: 0;
}

.slide-text {
  z-index: 2;
}
</style>