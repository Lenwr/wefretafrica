<script setup lang="ts">
usePageSeo('Électroménager d’occasion pas cher | WefretAfrica', 'Découvrez nos bons plans électroménager d’occasion. Visite et test sur rendez-vous, achat pour la France ou expédition vers l’Afrique.')

const products = [
  { ref: 'BP-001', name: 'Réfrigérateur américain Bosch', price: 160, image: '/bons-plans/bosch-americain.jpg', category: 'Réfrigérateur' },
  { ref: 'BP-002', name: 'Réfrigérateur combiné LG', price: 110, image: '/bons-plans/lg-refrigerateur.jpg', category: 'Réfrigérateur' },
  { ref: 'BP-003', name: 'Réfrigérateur combiné Gorenje', price: 60, image: '/bons-plans/gorenje-refrigerateur.jpg', category: 'Réfrigérateur' },
  { ref: 'BP-004', name: 'Réfrigérateur combiné Hotpoint Ariston', price: 90, image: '/bons-plans/hotpoint-refrigerateur.jpg', category: 'Réfrigérateur' },
  { ref: 'BP-005', name: 'Réfrigérateur noir', price: 90, image: '/bons-plans/refrigerateur-noir.jpg', category: 'Réfrigérateur' },
  { ref: 'BP-006', name: 'Sèche-linge Beko', price: 80, image: '/bons-plans/beko-seche-linge.jpg', category: 'Lavage' },
  { ref: 'BP-007', name: 'Four encastrable Siemens', price: 60, image: '/bons-plans/siemens-four.jpg', category: 'Cuisson' },
  { ref: 'BP-008', name: 'Micro-ondes Samsung', price: 30, image: '/bons-plans/samsung-micro-ondes.jpg', category: 'Cuisson' },
  { ref: 'BP-009', name: 'Micro-ondes grill Daewoo', price: 30, image: '/bons-plans/daewoo-micro-ondes.jpg', category: 'Cuisson' },
  { ref: 'BP-010', name: 'Lave-linge Samsung', price: 80, image: '/bons-plans/samsung-lave-linge.jpg', category: 'Lavage' }
]

const selectedProduct = ref<typeof products[number] | null>(null)

const openImage = (product: typeof products[number]) => {
  selectedProduct.value = product
  if (import.meta.client) document.body.style.overflow = 'hidden'
}

const closeImage = () => {
  selectedProduct.value = null
  if (import.meta.client) document.body.style.overflow = ''
}

const handleKeydown = (event: KeyboardEvent) => {
  if (event.key === 'Escape') closeImage()
}

onMounted(() => document.addEventListener('keydown', handleKeydown))
onBeforeUnmount(() => {
  document.removeEventListener('keydown', handleKeydown)
  document.body.style.overflow = ''
})

const whatsappLink = (product: typeof products[number]) => {
  const message = `Bonjour, je suis intéressé(e) par ${product.name} (${product.ref}) à ${product.price} €. Est-il toujours disponible ? Je souhaite le voir/tester ou connaître les possibilités d'expédition.`
  return `https://wa.me/33676492528?text=${encodeURIComponent(message)}`
}

useHead({
  link: [{ rel: 'canonical', href: 'https://www.wefretafrica.com/bons-plans' }],
  script: [{
    type: 'application/ld+json',
    innerHTML: JSON.stringify({
      '@context': 'https://schema.org',
      '@type': 'ItemList',
      name: 'Bons plans électroménager WefretAfrica',
      itemListElement: products.map((product, index) => ({
        '@type': 'ListItem', position: index + 1,
        item: { '@type': 'Product', name: product.name, image: `https://www.wefretafrica.com${product.image}`, sku: product.ref, itemCondition: 'https://schema.org/UsedCondition', offers: { '@type': 'Offer', price: product.price, priceCurrency: 'EUR', availability: 'https://schema.org/LimitedAvailability' } }
      }))
    })
  }]
})
</script>

<template>
  <main>
    <SiteHeader />
    <section class="deals-hero">
      <div>
        <p class="eyebrow">Bons plans · arrivages limités</p>
        <h1>De l’électroménager d’occasion à <em>petit prix.</em></h1>
        <p>Choisissez votre appareil, venez le voir et le tester sur rendez-vous, puis emportez-le pour la France ou demandez son expédition vers l’Afrique.</p>
        <div class="actions">
          <a class="btn" href="#produits">Voir les appareils</a>
          <a class="btn ghost" href="https://wa.me/33676492528?text=Bonjour%2C%20je%20souhaite%20prendre%20rendez-vous%20pour%20voir%20vos%20appareils%20d%27occasion." target="_blank" rel="noopener">Prendre rendez-vous</a>
        </div>
      </div>
      <div class="deals-hero-card"><span>Dès</span><strong>30 €</strong><small>Prix de l’appareil<br>transport non inclus</small></div>
    </section>

    <section class="deals-reassurance" aria-label="Informations pratiques">
      <article><span>01</span><div><b>Produits d’occasion</b><small>Des prix accessibles, dans la limite des stocks.</small></div></article>
      <article><span>02</span><div><b>Visite et test</b><small>Sur rendez-vous avant votre décision.</small></div></article>
      <article><span>03</span><div><b>France ou Afrique</b><small>À emporter ou à faire expédier séparément.</small></div></article>
    </section>

    <section id="produits" class="deals-catalog">
      <div class="deals-heading">
        <div><p class="kicker">Disponible actuellement</p><h2>Nos appareils <em>d’occasion</em></h2></div>
        <p>Les quantités sont limitées. Contactez-nous avant de vous déplacer pour confirmer la disponibilité.</p>
      </div>
      <div class="product-grid">
        <article v-for="product in products" :key="product.ref" class="product-card">
          <button class="product-image" type="button" :aria-label="`Agrandir la photo de ${product.name}`" @click="openImage(product)"><img :src="product.image" :alt="`${product.name} d’occasion`" loading="lazy" decoding="async"><span>Occasion</span><b class="image-zoom-hint" aria-hidden="true">＋ Agrandir</b></button>
          <div class="product-content">
            <div class="product-meta"><span>{{ product.category }}</span><small>{{ product.ref }}</small></div>
            <h2>{{ product.name }}</h2>
            <p class="product-price">{{ product.price }} €</p>
            <ul><li>Visite et test sur rendez-vous</li><li>Achat en France ou envoi vers l’Afrique</li></ul>
            <a class="btn product-button" :href="whatsappLink(product)" target="_blank" rel="noopener">Ce produit m’intéresse</a>
          </div>
        </article>
      </div>
      <p class="deals-disclaimer">Prix indiqués pour l’appareil uniquement. Les frais de livraison ou d’expédition ne sont pas inclus et font l’objet d’un devis séparé. Disponibilité à confirmer sur WhatsApp.</p>
    </section>

    <section class="deals-final">
      <div><p class="kicker">Un appareil vous plaît ?</p><h2>Réservez votre visite <em>avant qu’il ne parte.</em></h2><p>Envoyez-nous la référence du produit. Nous vous confirmerons sa disponibilité et le rendez-vous.</p></div>
      <a class="btn" href="https://wa.me/33676492528?text=Bonjour%2C%20je%20souhaite%20des%20informations%20sur%20vos%20appareils%20d%27occasion." target="_blank" rel="noopener">Écrire sur WhatsApp →</a>
    </section>
    <Teleport to="body">
      <div v-if="selectedProduct" class="product-lightbox" role="dialog" aria-modal="true" :aria-label="`Photo agrandie de ${selectedProduct.name}`" @click.self="closeImage">
        <button class="lightbox-close" type="button" aria-label="Fermer la photo" @click="closeImage">×</button>
        <figure>
          <img :src="selectedProduct.image" :alt="`${selectedProduct.name} d’occasion en grand format`">
          <figcaption><span>{{ selectedProduct.name }}</span><strong>{{ selectedProduct.price }} €</strong></figcaption>
        </figure>
      </div>
    </Teleport>
    <SiteFooter />
  </main>
</template>
