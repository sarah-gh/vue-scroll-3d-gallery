<template>
    <!-- Overlay section for text animation (no pin, uses Gallery3D's scroll trigger) -->
    <div ref="pinSectionRef" class="text-animate__pin-section">
        <div class="text-animate text-white w-full h-full flex flex-col items-center">
            <div 
                v-for="(textItem, textIndex) in texts" 
                :key="textIndex"
                :ref="el => { if (el) textContainerRefs[textIndex] = el }"
                class="text-animate__text-wrapper w-full"
            >
                <div 
                    :ref="el => { if (el) textContainersRefs[textIndex] = el }"
                    class="text-animate__container w-full"
                >
                    <div 
                        class="text-animate__text text-[200px] leading-none whitespace-nowrap font-bold"
                        :class="{ 'text-active': activeTextIndex === textIndex }"
                >
                    <span 
                            v-for="(char, charIndex) in textItem" 
                            :key="`${textIndex}-${charIndex}`"
                            :ref="el => { 
                                if (el) {
                                    const key = `${textIndex}-${charIndex}`;
                                    if (!charRefs[textIndex]) charRefs[textIndex] = {};
                                    charRefs[textIndex][charIndex] = el;
                                }
                            }"
                        class="text-animate__char"
                            :style="getTextStyle(textIndex)"
                    >{{ char === ' ' ? '\u00A0' : char }}</span>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>

<script setup> 
import { onMounted, onUnmounted, ref, nextTick, computed } from 'vue';
import { gsap } from 'gsap';
import { ScrollTrigger } from 'gsap/ScrollTrigger';

// Props for synchronization with Gallery3D
const props = defineProps({
    // Gallery3D configuration
    totalImages: {
        type: Number,
        default: 15, // Total number of images in gallery
    },
    slideDuration: {
        type: Number,
        default: 1, // Duration per slide in scroll progress (should match Gallery3D)
    },
    // Text animation configuration
    imagesPerText: {
        type: Number,
        default: null, // If null, will be calculated as totalImages / texts.length
    },
    // Manual speed override (optional)
    manualScrollSpeeds: {
        type: Array,
        default: null, // If provided, will use these speeds instead of calculated ones
    },
    // Gallery3D scroll configuration (for synchronization)
    galleryTotalScrollDistance: {
        type: Number,
        default: null, // Total scroll distance from Gallery3D (intro + animation + outro)
    },
    galleryAnimationStartOffset: {
        type: Number,
        default: 1, // Intro height in viewport heights (default: 1)
    },
    // Gallery3D trigger element (optional, for synchronization)
    galleryTrigger: {
        type: Object,
        default: null, // If provided, will use this as trigger instead of pinSectionRef
    },
});

// Array of texts to animate sequentially
const texts = ref([
    '360° INTERIOR AND EXTERIOR VIEWS LED WALL WITH TOUCH SCREEN ON SITE COVER DESIGN AND PREFABRICATION',
    'SECOND TEXT ANIMATION WITH HORIZONTAL SCROLL EFFECT AND 3D TRANSFORM',
    'THIRD TEXT ANIMATION SEQUENTIAL SCROLLING WITH CONCAVE EFFECT'
]);

// Calculate images per text if not provided
const imagesPerText = computed(() => {
    if (props.imagesPerText !== null) {
        return props.imagesPerText;
    }
    return Math.floor(props.totalImages / texts.value.length);
});

/**
 * Calculate scroll speed for a text based on its scroll distance and target duration
 * 
 * FORMULA FOR CALCULATING SCROLL SPEED:
 * ======================================
 * 
 * speed = (actualScrollDistance / viewportHeight) / (imagesPerText * slideDuration)
 * 
 * Where:
 * - actualScrollDistance: The actual horizontal scroll distance of the text (in pixels)
 * - viewportHeight: Height of the viewport (window.innerHeight)
 * - imagesPerText: Number of images this text should animate with
 * - slideDuration: Duration per slide in scroll progress units (from Gallery3D)
 * 
 * EXPLANATION:
 * ============
 * 
 * 1. We want each text to animate for exactly (imagesPerText * slideDuration) progress units
 * 2. The effective scroll distance = actualScrollDistance / speed
 * 3. We want: effectiveDistance = imagesPerText * slideDuration
 * 4. Therefore: actualScrollDistance / speed = imagesPerText * slideDuration
 * 5. Solving for speed: speed = actualScrollDistance / (imagesPerText * slideDuration)
 * 
 * EXAMPLE:
 * ========
 * 
 * If you have:
 * - 15 images total
 * - 3 texts
 * - slideDuration = 1
 * - imagesPerText = 5 (15 / 3 = 5)
 * - actualScrollDistance = 3000px
 * - viewportHeight = 1000px
 * 
 * Then:
 * - scrollDistanceInProgressUnits = 3000 / 1000 = 3
 * - targetDuration = 5 * 1 = 5
 * - speed = 3 / 5 = 0.6
 * 
 * This means the text will move at 0.6x speed, making it take 5 progress units
 * (same as 5 images) to complete its animation.
 * 
 * TO CHANGE THE RATIO:
 * ====================
 * 
 * If you want a text to animate with 4 images instead of 5:
 * - Set imagesPerText = 4
 * - The speed will automatically adjust
 * 
 * If you want a text to animate with 6 images:
 * - Set imagesPerText = 6
 * - The speed will automatically adjust
 * 
 * @param {number} actualScrollDistance - The actual scroll distance of the text (in pixels)
 * @param {number} imagesPerText - Number of images this text should animate with
 * @param {number} slideDuration - Duration per slide in scroll progress
 * @returns {number} The calculated scroll speed
 */
const calculateScrollSpeed = (actualScrollDistance, imagesPerText, slideDuration) => {
    if (actualScrollDistance <= 0) return 1.0;
    
    // Target duration in scroll progress units
    const targetDuration = imagesPerText * slideDuration;
    
    // Convert scroll distance to scroll progress units (assuming 1 viewport height = 1 progress unit)
    // In TextAnimate, scroll distance is in pixels, but we need to convert it to progress units
    // For now, we'll use a conversion factor: 1 viewport height = window.innerHeight pixels
    const viewportHeight = window.innerHeight;
    const scrollDistanceInProgressUnits = actualScrollDistance / viewportHeight;
    
    // Calculate speed: we want effectiveDistance = targetDuration
    // effectiveDistance = actualScrollDistance / speed
    // So: actualScrollDistance / speed = targetDuration
    // Therefore: speed = actualScrollDistance / targetDuration
    const speed = scrollDistanceInProgressUnits / targetDuration;
    
    return speed;
};

// Array of scroll speeds for each text (will be calculated automatically)
const scrollSpeeds = ref([]);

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

const textContainerRefs = ref([]); // Array of refs for each text wrapper
const textContainersRefs = ref([]); // Array of refs for each text container
const pinSectionRef = ref(null);
const charRefs = ref([]); // Object: { textIndex: { charIndex: element } }
const updateTrigger = ref(0); // Reactive trigger to force style recalculation
const activeTextIndex = ref(-1); // Index of currently active text (-1 means none)
let scrollTriggerInstances = []; // Array of ScrollTrigger instances for each text
let resizeTimeout = null;

// Momentum/inertia variables for each text
let scrollProxy = []; // Array of proxy objects for smooth interpolation
let quickToX = []; // Array of GSAP quickTo functions for momentum
let momentumUpdateFrame = []; // Array of animation frame IDs
let isScrolling = []; // Array of scrolling states
let lastScrollTime = []; // Array of last scroll times
const MOMENTUM_DECAY = 0.92; // Decay factor for momentum after scroll stops
const MIN_VELOCITY = 0.5; // Minimum velocity to continue momentum

// Calculate horizontal scroll distance for a specific text
const calculateScrollDistance = (textIndex) => {
    if (!textContainersRefs.value[textIndex]) return 0;
    const textElement = textContainersRefs.value[textIndex].querySelector('.text-animate__text');
    if (!textElement) return 0;
    const scrollWidth = textElement.scrollWidth;
    const viewportWidth = window.innerWidth;
    const distance = scrollWidth - viewportWidth;
    return Math.max(0, distance);
};

// Update character styles during scroll for a specific text
const updateCharacterStyles = (textIndex) => {
    if (!charRefs.value[textIndex]) return;
    
    const viewportWidth = window.innerWidth;
    const viewportCenter = viewportWidth / 2;
    
    // Update each character's style based on its current position
    Object.keys(charRefs.value[textIndex]).forEach((charIndex) => {
        const charEl = charRefs.value[textIndex][charIndex];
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

// Update all texts' character styles
const updateAllCharacterStyles = () => {
    texts.value.forEach((_, textIndex) => {
        updateCharacterStyles(textIndex);
    });
};


// Momentum update loop - smooth interpolation between scroll position and target
const updateMomentum = (textIndex) => {
    if (!textContainersRefs.value[textIndex] || !quickToX[textIndex]) return;
    
    const now = performance.now();
    const timeSinceLastScroll = now - lastScrollTime[textIndex];
    
    // Get current container position
    const currentX = gsap.getProperty(textContainersRefs.value[textIndex], 'x') || 0;
    
    // If user stopped scrolling, apply momentum decay
    if (!isScrolling[textIndex] && timeSinceLastScroll > 50) {
        // Calculate distance to target
        const distanceToTarget = scrollProxy[textIndex].x - currentX;
        
        // Apply momentum decay - gradually reduce distance
        if (Math.abs(distanceToTarget) > MIN_VELOCITY) {
            // Continue moving toward target with decay
            scrollProxy[textIndex].x = currentX + (distanceToTarget * MOMENTUM_DECAY);
        } else {
            // Close enough - snap to target and stop
            scrollProxy[textIndex].x = currentX;
            quickToX[textIndex](scrollProxy[textIndex].x);
            momentumUpdateFrame[textIndex] = null;
            return;
        }
    }
    
    // Update container position using quickTo for smooth interpolation
    // quickTo will smoothly animate toward scrollProxy.x
    quickToX[textIndex](scrollProxy[textIndex].x);
    
    // Update character styles for this text
    updateCharacterStyles(textIndex);
    
    // Continue momentum loop
    momentumUpdateFrame[textIndex] = requestAnimationFrame(() => updateMomentum(textIndex));
};

// Setup ScrollTrigger animation with momentum/inertia for sequential texts
const setupScrollTrigger = () => {
    if (!pinSectionRef.value || textContainersRefs.value.length === 0) return;
    
    // Clean up existing ScrollTriggers
    scrollTriggerInstances.forEach(instance => {
        if (instance) instance.kill();
    });
    scrollTriggerInstances = [];
    
    // Stop all momentum loops
    momentumUpdateFrame.forEach(frame => {
        if (frame) cancelAnimationFrame(frame);
    });
    momentumUpdateFrame = [];
    
    // Initialize arrays for each text
    const scrollDistances = []; // Actual scroll distance for each text
    const effectiveScrollDistances = []; // Effective distance considering speed (for timeline)
    let totalScrollDistance = 0;
    
    // Calculate scroll speeds if not provided manually
    if (props.manualScrollSpeeds === null || props.manualScrollSpeeds.length === 0) {
        // Calculate speeds for each text based on gallery configuration
        scrollSpeeds.value = [];
        texts.value.forEach((_, textIndex) => {
            const distance = calculateScrollDistance(textIndex);
            if (distance > 0) {
                const speed = calculateScrollSpeed(distance, imagesPerText.value, props.slideDuration);
                scrollSpeeds.value[textIndex] = speed;
            } else {
                scrollSpeeds.value[textIndex] = 1.0;
            }
        });
    } else {
        // Use manually provided speeds
        scrollSpeeds.value = props.manualScrollSpeeds;
    }
    
    // Calculate scroll distance for each text and initialize arrays
    texts.value.forEach((_, textIndex) => {
        const distance = calculateScrollDistance(textIndex);
        scrollDistances.push(distance);
        
        // Get scroll speed for this text (default to 1.0 if not set)
        const speed = scrollSpeeds.value[textIndex] || 1.0;
        
        // Effective distance is the actual distance divided by speed
        // Higher speed = less effective distance = faster animation
        // Lower speed = more effective distance = slower animation
        const effectiveDistance = distance / speed;
        effectiveScrollDistances.push(effectiveDistance);
        totalScrollDistance += effectiveDistance;
        
        // Initialize arrays for this text
        scrollProxy[textIndex] = { x: 0 };
        quickToX[textIndex] = null;
        momentumUpdateFrame[textIndex] = null;
        isScrolling[textIndex] = false;
        lastScrollTime[textIndex] = 0;
        
        // Reset container position
        if (textContainersRefs.value[textIndex]) {
            gsap.set(textContainersRefs.value[textIndex], { x: 0 });
        }
    });
    
    if (totalScrollDistance <= 0) {
        // No need to scroll if content fits in viewport
        return;
    }
    
    // Create quickTo functions for each text
    texts.value.forEach((_, textIndex) => {
        if (textContainersRefs.value[textIndex]) {
            quickToX[textIndex] = gsap.quickTo(textContainersRefs.value[textIndex], 'x', {
        duration: 0.3,
        ease: 'power1.out',
        force3D: true
    });
        }
    });
    
    // Calculate total scroll distance for synchronization with Gallery3D
    // If galleryTotalScrollDistance is provided, use it; otherwise use calculated totalScrollDistance
    const galleryTotalProgress = props.totalImages * props.slideDuration;
    const galleryTotalDistance = props.galleryTotalScrollDistance || 
        (props.galleryAnimationStartOffset + galleryTotalProgress + 1); // intro + animation + outro
    const textAnimationStartOffset = props.galleryAnimationStartOffset || 1;
    
    // Create ScrollTrigger for the entire section
    // Find Gallery3D's wrapper element to use as trigger
    // Gallery3D uses .slider-3d-wrapper as root, but we need to find the pinned container
    // The container is .slider-3d-container which is pinned
    let triggerElement = props.galleryTrigger;
    
    if (!triggerElement) {
        // Try to find Gallery3D's container element
        const galleryContainer = document.querySelector('.slider-3d-container');
        if (galleryContainer) {
            triggerElement = galleryContainer;
        } else {
            // Fallback to our own element
            triggerElement = pinSectionRef.value;
        }
    }
    
    const shouldPin = false; // Never pin when syncing with Gallery3D
    
    const masterTL = gsap.timeline({
        scrollTrigger: {
            trigger: triggerElement,
            pin: shouldPin,
            scrub: 1,
            start: 'top top',
            end: () => `+=${window.innerHeight * galleryTotalDistance}`,
            invalidateOnRefresh: true,
            onUpdate: (self) => {
                // Calculate overall progress (0 to galleryTotalDistance)
                const rawProgress = self.progress * galleryTotalDistance;
                
                // Calculate animation progress (subtract intro offset)
                // Animation starts after intro section
                let animationProgress = rawProgress - textAnimationStartOffset;
                if (animationProgress < 0) animationProgress = 0;
                if (animationProgress > galleryTotalProgress) animationProgress = galleryTotalProgress;
                
                // Normalize animation progress to 0-1 range for text animation
                const overallProgress = animationProgress / galleryTotalProgress;
                
                let accumulatedEffectiveDistance = 0;
                
                // Determine which text should be animating and update it
                texts.value.forEach((_, textIndex) => {
                    const speed = scrollSpeeds.value[textIndex] || 1.0;
                    const actualDistance = scrollDistances[textIndex];
                    const effectiveDistance = effectiveScrollDistances[textIndex];
                    
                    // Calculate total effective distance for normalization
                    const totalEffectiveDistance = effectiveScrollDistances.reduce((sum, d) => sum + d, 0);
                    
                    const textStart = accumulatedEffectiveDistance / totalEffectiveDistance;
                    const textEnd = (accumulatedEffectiveDistance + effectiveDistance) / totalEffectiveDistance;
                    
                    if (overallProgress >= textStart && overallProgress <= textEnd) {
                        // This text is currently animating
                        activeTextIndex.value = textIndex; // Mark as active
                        
                        // Calculate progress within this text's range (0 to 1)
                        const textProgress = (overallProgress - textStart) / (textEnd - textStart);
                        
                        // Apply speed to progress: higher speed means faster movement
                        // The actual distance is always the same, but we move through it faster/slower
                        const speedAdjustedProgress = textProgress * speed;
                        const clampedProgress = Math.min(speedAdjustedProgress, 1.0); // Clamp to 1.0
                        
                        const targetX = -clampedProgress * actualDistance;
                        
                        scrollProxy[textIndex].x = targetX;
                        isScrolling[textIndex] = true;
                        lastScrollTime[textIndex] = performance.now();
                
                // Start momentum loop if not already running
                        if (!momentumUpdateFrame[textIndex]) {
                            momentumUpdateFrame[textIndex] = requestAnimationFrame(() => updateMomentum(textIndex));
                        }
                    } else if (overallProgress > textEnd) {
                        // This text has finished - set to final position
                        if (activeTextIndex.value === textIndex) {
                            activeTextIndex.value = -1; // Clear active state
                        }
                        scrollProxy[textIndex].x = -actualDistance;
                        isScrolling[textIndex] = false;
                    } else {
                        // This text hasn't started yet - keep at 0
                        if (activeTextIndex.value === textIndex) {
                            activeTextIndex.value = -1; // Clear active state
                        }
                        scrollProxy[textIndex].x = 0;
                        isScrolling[textIndex] = false;
                    }
                    
                    // Update character styles for all texts
                    updateCharacterStyles(textIndex);
                    
                    accumulatedEffectiveDistance += effectiveDistance;
                });
            },
            onEnter: () => {
                // Initial style update when entering the trigger
                activeTextIndex.value = -1; // Reset active text
                updateAllCharacterStyles();
            },
            onLeave: () => {
                // Final style update when leaving the trigger
                activeTextIndex.value = -1; // Clear active text
                texts.value.forEach((_, textIndex) => {
                    isScrolling[textIndex] = false;
                });
                updateAllCharacterStyles();
            },
            onLeaveBack: () => {
                // User scrolled back before the trigger
                activeTextIndex.value = -1; // Clear active text
                texts.value.forEach((_, textIndex) => {
                    isScrolling[textIndex] = false;
                });
                updateAllCharacterStyles();
            },
            onEnterBack: () => {
                // User scrolled back into the trigger
                activeTextIndex.value = -1; // Reset active text
                updateAllCharacterStyles();
            }
        }
    });
    
    // Store ScrollTrigger instance
    scrollTriggerInstances.push(masterTL.scrollTrigger);
    
    // Start momentum loops for all texts (they'll only run when active)
    texts.value.forEach((_, textIndex) => {
        if (scrollDistances[textIndex] > 0) {
            momentumUpdateFrame[textIndex] = requestAnimationFrame(() => updateMomentum(textIndex));
        }
    });
    
    // Initial style update
    nextTick(() => {
        updateAllCharacterStyles();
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
        updateAllCharacterStyles();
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
        updateAllCharacterStyles();
    }, 100);
    
    // Add resize listener
    window.addEventListener('resize', handleResize);
    
    // Refresh ScrollTrigger on window load
    window.addEventListener('load', handleLoad);
});

onUnmounted(() => {
    // Cancel all momentum loops
    momentumUpdateFrame.forEach(frame => {
        if (frame) cancelAnimationFrame(frame);
    });
    momentumUpdateFrame = [];
    
    // Clear resize timeout
    if (resizeTimeout) {
        clearTimeout(resizeTimeout);
        resizeTimeout = null;
    }
    
    // Remove event listeners
    window.removeEventListener('resize', handleResize);
    window.removeEventListener('load', handleLoad);
    
    // Clean up all ScrollTriggers
    scrollTriggerInstances.forEach(instance => {
        if (instance) instance.kill();
    });
    scrollTriggerInstances = [];
    
    // Kill all ScrollTriggers created by this component (safety measure)
    ScrollTrigger.getAll().forEach(trigger => {
        if (trigger.vars?.trigger === pinSectionRef.value) {
            trigger.kill();
        }
    });
    
    // Reset momentum variables
    quickToX = [];
    scrollProxy = [];
    isScrolling = [];
    lastScrollTime = [];
});

const getTextStyle = (textIndex) => {
  // Access updateTrigger to make this function reactive
  updateTrigger.value; // This makes the function reactive to resize events
  
  // Determine color based on active state
  // Active text: white, inactive text: gray
  const isActive = activeTextIndex.value === textIndex;
  const textColor = isActive ? 'rgba(255, 255, 255, 1)' : 'rgba(128, 128, 128, 0.5)';
  
  // Initial/default styles - these will be updated dynamically during scroll
  // The actual styles are now applied via GSAP in updateCharacterStyles()
  // Keep scale at 1.0 to maintain consistent character size
  return {
    transform: 'translate3d(0, 0, 0) rotateY(0deg) scale(1)',
    color: textColor,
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
  background: transparent;
}

.text-animate__text {
  transition: color 0.3s ease;
}

.text-animate__pin-section {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 5;
  display: flex;
  align-items: center;
  justify-content: center;
}

.text-animate__container {
  position: relative;
  width: 100%;
  transform-style: preserve-3d;
  /* perspective: 1000px; */
  will-change: transform;
}

.text-animate__text-wrapper {
  position: relative;
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0;
  padding: 0;
  line-height: 1;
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