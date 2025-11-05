<template>
  <div class="home-container">
    <Gallery3D 
      ref="galleryRef"
      :items="galleryItems"
      :slide-duration="slideDuration"
      :images-per-text="imagesPerText"
    />
  </div>
</template>

<script setup>
import { ref } from 'vue';
import Gallery3D from '@/components/gallery3D.vue';

// Gallery configuration
const slideDuration = 1; // Should match Gallery3D's slideDuration prop
const imagesPerText = 5; // Each text animates with 5 images (15 images / 3 texts = 5)

// Gallery items (you can customize this)
const galleryItems = ref([
  {
    id: 1,
    type: 'image',
    src: 'https://picsum.photos/1200/800?random=1',
    alt: 'Slide 1',
    title: '1 GENEROUS BRANDING',
    subtitle: '#A24D-0009/34',
    yOffset: 0,
    order: 1,
  },
  {
    id: 2,
    type: 'image',
    src: 'https://picsum.photos/1200/800?random=2',
    alt: 'Slide 2',
    title: '2 VANGUART',
    subtitle: '#Y15T-0008/34',
    yOffset: -150,
    order: 1,
  },
  {
    id: 3,
    type: 'image',
    src: 'https://picsum.photos/1200/800?random=3',
    alt: 'Slide 3',
    title: '3 LA MARQUE AU COEUR',
    subtitle: 'Brand Identity',
    yOffset: 100,
    order: 1,
  },
  {
    id: 4,
    type: 'image',
    src: 'https://picsum.photos/1200/800?random=4',
    alt: 'Slide 4',
    title: '4 EXPLORATION',
    subtitle: 'Creative Studio',
    yOffset: -200,
    order: 1,
  },
  {
    id: 5,
    type: 'image',
    src: 'https://picsum.photos/1200/800?random=5',
    alt: 'Slide 5',
    title: '5 MODERN DESIGN',
    subtitle: 'Design Studio',
    yOffset: 100,
    order: 1,
  },
  {
    id: 6,
    type: 'image',
    src: 'https://picsum.photos/1200/800?random=6',
    alt: 'Slide 6',
    title: '6 CREATIVE VISUALS',
    subtitle: 'Creative Studio',
    yOffset: -150,
    order: 2,
  },
  {
    id: 7,
    type: 'image',
    src: 'https://picsum.photos/1200/800?random=7',
    alt: 'Slide 7',
    title: '7 ARTISTIC EXPRESSION',
    subtitle: 'Art Studio',
    yOffset: 100,
    order: 2,
  },
  {
    id: 8,
    type: 'image',
    src: 'https://picsum.photos/1200/800?random=8',
    alt: 'Slide 8',
    title: '8 VISUAL STORYTELLING',
    subtitle: 'Story Studio',
    yOffset: -200,
    order: 2,
  },
  {
    id: 9,
    type: 'image',
    src: 'https://picsum.photos/1200/800?random=9',
    alt: 'Slide 9',
    title: '9 DIGITAL ART',
    subtitle: 'Digital Studio',
    yOffset: 100,
    order: 2,
  },
  {
    id: 10,
    type: 'image',
    src: 'https://picsum.photos/1200/800?random=10',
    alt: 'Slide 10',
    title: '10 INNOVATIVE DESIGN',
    subtitle: 'Innovation Studio',
    yOffset: -150,
    order: 2,
  },
  {
    id: 11,
    type: 'image',
    src: 'https://picsum.photos/1200/800?random=11',
    alt: 'Slide 11',
    title: '11 CONTEMPORARY ART',
    subtitle: 'Art Gallery',
    yOffset: 100,
    order: 3,
  },
  {
    id: 12,
    type: 'image',
    src: 'https://picsum.photos/1200/800?random=12',
    alt: 'Slide 12',
    title: '12 VISUAL NARRATIVE',
    subtitle: 'Narrative Studio',
    yOffset: -200,
    order: 3,
  },
  {
    id: 13,
    type: 'image',
    src: 'https://picsum.photos/1200/800?random=13',
    alt: 'Slide 13',
    title: '13 CREATIVE VISUALS',
    subtitle: 'Creative Studio',
    yOffset: 100,
    order: 3,
  },
  {
    id: 14,
    type: 'image',
    src: 'https://picsum.photos/1200/800?random=14',
    alt: 'Slide 14',
    title: '14 CREATIVE VISUALS',
    subtitle: 'Creative Studio',
    yOffset: -200,
    order: 3,
  },
  {
    id: 15,
    type: 'image',
    src: 'https://picsum.photos/1200/800?random=15',
    alt: 'Slide 15',
    title: '15 CREATIVE VISUALS',
    subtitle: 'Creative Studio',
    yOffset: 100,
    order: 3,
  },
]);

const galleryRef = ref(null);
</script>

<style scoped>
.home-container {
  position: relative;
  width: 100%;
}
</style>
