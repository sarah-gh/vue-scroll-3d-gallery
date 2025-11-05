<template>
    <!-- Section before the pinned section (optional spacer) -->
    <section class="h-screen w-full"></section>
    
    <!-- Pinned section with horizontal scroll -->
    <section ref="pinSectionRef" class="text-animate__pin-section h-screen w-full relative overflow-hidden">
        <div class="text-animate text-white w-full h-full flex items-center justify-center">
            <div 
                ref="containerRef"
                class="text-animate__container w-full"
                
            >
                <div 
                    ref="textContainerRef" 
                    class="text-animate__text py-[50px] text-[200px] leading-none whitespace-nowrap font-bold"
                >
                    <span 
                        v-for="(char, index) in text" 
                        :key="index"
                        :ref="el => { if (el) charRefs[index] = el }"
                        class="text-animate__char"
                        :style="getTextStyle()"
                    >{{ char === ' ' ? '\u00A0' : char }}</span>
                </div>
            </div>
        </div>
    </section>
    
    <!-- Section after the pinned section (optional spacer) -->
    <section class="h-screen w-full"></section>
</template>

<script setup> 
import { onMounted, onUnmounted, ref, nextTick } from 'vue';
import { gsap } from 'gsap';
import { ScrollTrigger } from 'gsap/ScrollTrigger';

const text = ref('360° INTERIOR AND EXTERIOR VIEWS LED WALL WITH TOUCH SCREEN ON SITE COVER DESIGN AND PREFABRICATION');
gsap.registerPlugin(ScrollTrigger);

// ===== تنظیمات شدت افکت مقعر =====
// این متغیرها شدت افکت مقعر را کنترل می‌کنند:
const CONCAVE_CONFIG = {
  rotationIntensity: 10,        // شدت چرخش (rotateY): هر چه بیشتر = چرخش بیشتر
  translateXIntensity: 6,        // شدت جابجایی افقی: هر چه بیشتر = جابجایی بیشتر به چپ/راست
  translateYIntensity: 150,       // شدت جابجایی عمودی: هر چه بیشتر = انحنا عمودی بیشتر
  verticalCurvature: -0.12,        // شدت انحنا عمودی (iy): منفی = مقعر، مثبت = محدب
  centerThreshold: 0.01,          // حد آستانه مرکز: هر چه کمتر = ناحیه مرکزی کوچکتر
  stateReduction: 0.01,           // کاهش شدت افکت در نزدیکی مرکز
  centerScale: 0.9929,          // مقیاس کاراکترهای مرکز: هر چه کمتر = کوچکتر در مرکز
  edgeScale: 1.0,                // مقیاس کاراکترهای کناری: معمولاً 1.0
};

const textContainerRef = ref(null);
const containerRef = ref(null);
const pinSectionRef = ref(null);
const charRefs = ref([]);
const updateTrigger = ref(0); // Reactive trigger to force style recalculation
let scrollTriggerInstance = null;
let resizeTimeout = null;
let updateAnimationFrame = null;
let lastUpdateTime = 0;
const UPDATE_THROTTLE = 16; // ~60fps (milliseconds between updates)

// Momentum/inertia variables
let scrollProxy = { x: 0 }; // Proxy object for smooth interpolation
let quickToX = null; // GSAP quickTo function for momentum
let momentumUpdateFrame = null;
let isScrolling = false;
let lastScrollTime = 0;
const MOMENTUM_DECAY = 0.92; // Decay factor for momentum after scroll stops
const MIN_VELOCITY = 0.5; // Minimum velocity to continue momentum

// Calculate horizontal scroll distance
const calculateScrollDistance = () => {
    if (!textContainerRef.value) return 0;
    const scrollWidth = textContainerRef.value.scrollWidth;
    const viewportWidth = window.innerWidth;
    const distance = scrollWidth - viewportWidth;
    return Math.max(0, distance);
};

// Update character styles during scroll
const updateCharacterStyles = () => {
    if (!charRefs.value.length || !textContainerRef.value) return;
    
    const viewportWidth = window.innerWidth;
    const viewportCenter = viewportWidth / 2;
    
    // Update each character's style based on its current position
    charRefs.value.forEach((charEl) => {
        if (!charEl) return;
        
        const charRect = charEl.getBoundingClientRect();
        const charCenterX = charRect.left + charRect.width / 2;
        
        // Calculate distance from viewport center
        const distanceFromCenter = charCenterX - viewportCenter;
        const normalizedDistance = distanceFromCenter / viewportCenter; // -1 to 1
        
        // Calculate head: normalized distance from center
        // head ranges from -1 (left edge) to 1 (right edge), with 0 at center
        const head = normalizedDistance;
        
        // Calculate ahead: head squared (for quadratic effects)
        const ahead = head * head;
        
        // Calculate state: controls how much effect is applied
        const state = 1 - (Math.abs(head) * CONCAVE_CONFIG.stateReduction);
        
        const iy = CONCAVE_CONFIG.verticalCurvature;
        
        // Calculate transforms based on position (concave effect)
        // Keep scale at 1.0 to prevent stretching/compression
        // Remove translateX to maintain consistent spacing during horizontal scroll
        let rotateYValue = 0;
        let translateYValue = 0;
        let translateZValue = 0;
        
        // Only apply concave effect if far enough from center
        if (Math.abs(head) > CONCAVE_CONFIG.centerThreshold) {
            // Apply rotation and vertical translation for concave effect
            // Don't use translateX to avoid spacing/positioning issues during horizontal scroll
            rotateYValue = head * -CONCAVE_CONFIG.rotationIntensity * state;
            translateYValue = iy * CONCAVE_CONFIG.translateYIntensity * ahead * state;
        }
        
        // Apply styles using GSAP for smooth updates
        // Keep scale at 1.0 to maintain consistent character size
        // Use only rotateY and translateY for concave effect (no translateX)
        gsap.set(charEl, {
            transform: `translate3d(0, ${translateYValue}%, ${translateZValue}px) rotateY(${rotateYValue}deg) scale(1)`,
            force3D: true
        });
    });
};

// Throttled update function for performance
const throttledUpdateStyles = () => {
    const now = performance.now();
    
    if (now - lastUpdateTime >= UPDATE_THROTTLE) {
        updateCharacterStyles();
        lastUpdateTime = now;
        updateAnimationFrame = null;
    } else {
        if (!updateAnimationFrame) {
            updateAnimationFrame = requestAnimationFrame(() => {
                throttledUpdateStyles();
            });
        }
    }
};

// Momentum update loop - smooth interpolation between scroll position and target
const updateMomentum = () => {
    if (!containerRef.value || !quickToX) return;
    
    const now = performance.now();
    const timeSinceLastScroll = now - lastScrollTime;
    
    // Get current container position
    const currentX = gsap.getProperty(containerRef.value, 'x') || 0;
    
    // If user stopped scrolling, apply momentum decay
    if (!isScrolling && timeSinceLastScroll > 50) {
        // Calculate distance to target
        const distanceToTarget = scrollProxy.x - currentX;
        
        // Apply momentum decay - gradually reduce distance
        if (Math.abs(distanceToTarget) > MIN_VELOCITY) {
            // Continue moving toward target with decay
            scrollProxy.x = currentX + (distanceToTarget * MOMENTUM_DECAY);
        } else {
            // Close enough - snap to target and stop
            scrollProxy.x = currentX;
            quickToX(scrollProxy.x);
            momentumUpdateFrame = null;
            return;
        }
    }
    
    // Update container position using quickTo for smooth interpolation
    // quickTo will smoothly animate toward scrollProxy.x
    quickToX(scrollProxy.x);
    
    // Update character styles
    throttledUpdateStyles();
    
    // Continue momentum loop
    momentumUpdateFrame = requestAnimationFrame(updateMomentum);
};

// Setup ScrollTrigger animation with momentum/inertia
const setupScrollTrigger = () => {
    if (!containerRef.value || !pinSectionRef.value || !textContainerRef.value) return;
    
    // Clean up existing ScrollTrigger if any
    if (scrollTriggerInstance) {
        scrollTriggerInstance.kill();
        scrollTriggerInstance = null;
    }
    
    // Stop momentum loop if running
    if (momentumUpdateFrame) {
        cancelAnimationFrame(momentumUpdateFrame);
        momentumUpdateFrame = null;
    }
    
    // Calculate horizontal scroll distance
    const scrollDistance = calculateScrollDistance();
    
    if (scrollDistance <= 0) {
        // No need to scroll if content fits in viewport
        return;
    }
    
    // Reset container position and proxy
    gsap.set(containerRef.value, { x: 0 });
    scrollProxy.x = 0;
    isScrolling = false;
    
    // Create quickTo function for smooth momentum interpolation
    // Lower duration = more responsive, higher = more momentum
    quickToX = gsap.quickTo(containerRef.value, 'x', {
        duration: 0.3,
        ease: 'power1.out',
        force3D: true
    });
    
    // Create GSAP timeline for horizontal scroll
    // Use scrub: 1 for smooth interpolation (value between 0.5-3, higher = more smoothing)
    const tl = gsap.timeline({
        scrollTrigger: {
            trigger: pinSectionRef.value,
            pin: true,
            scrub: 1, // Smooth scrubbing with slight delay for inertia feel
            start: 'top top',
            end: () => `+=${scrollDistance}`,
            invalidateOnRefresh: true,
            onUpdate: (self) => {
                // Mark that user is actively scrolling
                isScrolling = true;
                lastScrollTime = performance.now();
                
                // Calculate target position based on scroll progress
                const progress = self.progress;
                const targetX = -progress * scrollDistance;
                
                // Update proxy directly - quickTo will handle smooth interpolation
                scrollProxy.x = targetX;
                
                // Start momentum loop if not already running
                if (!momentumUpdateFrame) {
                    momentumUpdateFrame = requestAnimationFrame(updateMomentum);
                }
            },
            onEnter: () => {
                // Initial style update when entering the trigger
                isScrolling = true;
                lastScrollTime = performance.now();
                updateCharacterStyles();
            },
            onLeave: () => {
                // Final style update when leaving the trigger
                isScrolling = false;
                updateCharacterStyles();
            },
            onLeaveBack: () => {
                // User scrolled back before the trigger
                isScrolling = false;
                updateCharacterStyles();
            },
            onEnterBack: () => {
                // User scrolled back into the trigger
                isScrolling = true;
                lastScrollTime = performance.now();
                updateCharacterStyles();
            }
        }
    });
    
    // Animate container horizontally (this provides the base animation)
    // The actual movement will be controlled by momentum system
    tl.to(scrollProxy, {
        x: -scrollDistance,
        ease: 'none'
    });
    
    // Store ScrollTrigger instance for cleanup
    scrollTriggerInstance = tl.scrollTrigger;
    
    // Start momentum loop
    momentumUpdateFrame = requestAnimationFrame(updateMomentum);
    
    // Initial style update
    nextTick(() => {
        updateCharacterStyles();
    });
    
    // Refresh ScrollTrigger to ensure proper calculations
    ScrollTrigger.refresh();
};

// Handle window load event
const handleLoad = () => {
    ScrollTrigger.refresh();
};

// Update styles on window resize
const handleResize = () => {
    updateTrigger.value += 1;
    // Recalculate and refresh ScrollTrigger on resize
    // Use a debounce to avoid too many refreshes
    if (resizeTimeout) {
        clearTimeout(resizeTimeout);
    }
    resizeTimeout = setTimeout(() => {
        // Re-setup ScrollTrigger to recalculate distances
        setupScrollTrigger();
        // Update character styles after resize
        updateCharacterStyles();
        resizeTimeout = null;
    }, 150);
};

onMounted(async () => {
    await nextTick();
    // Trigger initial update after DOM is ready
    setTimeout(() => {
        updateTrigger.value += 1;
        // Setup ScrollTrigger after DOM is ready
        setupScrollTrigger();
        // Initial character style update
        updateCharacterStyles();
    }, 100);
    
    // Add resize listener
    window.addEventListener('resize', handleResize);
    
    // Refresh ScrollTrigger on window load
    window.addEventListener('load', handleLoad);
});

onUnmounted(() => {
    // Cancel any pending animation frames
    if (updateAnimationFrame) {
        cancelAnimationFrame(updateAnimationFrame);
        updateAnimationFrame = null;
    }
    
    if (momentumUpdateFrame) {
        cancelAnimationFrame(momentumUpdateFrame);
        momentumUpdateFrame = null;
    }
    
    // Clear resize timeout
    if (resizeTimeout) {
        clearTimeout(resizeTimeout);
        resizeTimeout = null;
    }
    
    // Remove event listeners
    window.removeEventListener('resize', handleResize);
    window.removeEventListener('load', handleLoad);
    
    // Clean up ScrollTrigger
    if (scrollTriggerInstance) {
        scrollTriggerInstance.kill();
        scrollTriggerInstance = null;
    }
    
    // Kill all ScrollTriggers created by this component (safety measure)
    ScrollTrigger.getAll().forEach(trigger => {
        if (trigger.vars?.trigger === pinSectionRef.value) {
            trigger.kill();
        }
    });
    
    // Reset momentum variables
    quickToX = null;
    scrollProxy.x = 0;
    isScrolling = false;
});

const getTextStyle = () => {
  // Access updateTrigger to make this function reactive
  updateTrigger.value; // This makes the function reactive to resize events
  
  // Initial/default styles - these will be updated dynamically during scroll
  // The actual styles are now applied via GSAP in updateCharacterStyles()
  // Keep scale at 1.0 to maintain consistent character size
  return {
    transform: 'translate3d(0, 0, 0) rotateY(0deg) scale(1)',
    color: 'rgba(255, 255, 255, 1)',
    transition: 'none', // Remove transition for smoother GSAP-controlled updates
    display: 'inline-block',
    transformOrigin: 'center center',
    transformStyle: 'preserve-3d',
    willChange: 'transform',
  };
};
</script>

<style scoped>
.text-animate {
  position: relative;
  background: #000;
}

.text-animate__pin-section {
  position: relative;
}

.text-animate__container {
  position: relative;
  width: 100%;
  transform-style: preserve-3d;
  /* perspective: 1000px; */
  will-change: transform;
}

.text-animate__text {
  position: relative;
  transform-style: preserve-3d;
  /* perspective: 1000px; */
  overflow: visible;
}

.text-animate__char {
  display: inline-block;
  transform-style: preserve-3d;
  transform-origin: center center;
  will-change: transform;
}
</style>