<script setup>
import { computed, ref } from 'vue';
import { Head, usePage } from '@inertiajs/vue3';
import Icon from '../../Components/Icon.vue';
import { money } from '../../lib/format';

const props = defineProps({
    product: { type: Object, required: true },
    paymentNumber: { type: String, default: '' },
});

const page = usePage();
const shopPhone = computed(() => String(page.props.site?.phone ?? '').replace(/\D/g, ''));
const sizes = computed(() => props.product.options?.sizes?.length ? props.product.options.sizes : ['S', 'M', 'L', 'XL', 'XXL']);
const designs = [
    { id: 'Balla Gaye 2', tag: 'BG 2', title: 'Team Balla Gaye 2', subtitle: 'Le Lion de Guédiawaye', tone: 'gold' },
    { id: 'Diop 2', tag: 'D2', title: 'Team Diop 2', subtitle: 'Fier de son champion', tone: 'red' },
    { id: 'Personnalisé', tag: 'TON NOM', title: 'Mon propre style', subtitle: 'Un texte à ton image', tone: 'green' },
];
const design = ref('Balla Gaye 2');
const size = ref('M');
const quantity = ref(1);
const customerName = ref('');
const customerPhone = ref('');
const city = ref('');
const address = ref('');
const paymentMethod = ref('Wave');
const customText = ref('');
const error = ref('');
const paymentOpen = ref(false);

const unitPrice = computed(() => Number(props.product.price ?? 0));
const total = computed(() => unitPrice.value * quantity.value);
const selectedDesign = computed(() => designs.find((item) => item.id === design.value) ?? designs[0]);
const hasPaymentNumber = computed(() => String(props.paymentNumber ?? '').replace(/\D/g, '').length >= 8);
const formattedPaymentNumber = computed(() => props.paymentNumber || 'Numéro de paiement à configurer');

function startOrder() {
    error.value = '';
    if (!customerName.value.trim() || !customerPhone.value.trim() || !city.value.trim() || !address.value.trim()) {
        error.value = 'Complète ton nom, ton téléphone et ton adresse de livraison.';
        return;
    }
    if (!unitPrice.value) {
        error.value = 'Le prix du T-shirt doit être configuré avant de prendre les commandes.';
        return;
    }
    paymentOpen.value = true;
}

function sendWhatsApp() {
    if (!shopPhone.value) {
        error.value = 'Le numéro WhatsApp du vendeur doit être configuré.';
        paymentOpen.value = false;
        return;
    }
    const lines = [
        '🛍️ *COMMANDE T-SHIRT SUPPORTER*',
        '━━━━━━━━━━━━━━━━━━',
        '👕 Modèle : ' + design.value,
        '📏 Taille : ' + size.value,
        '🔢 Quantité : ' + quantity.value,
        '✍️ Texte personnalisé : ' + (customText.value.trim() || 'Aucun'),
        '💰 Prix unitaire : ' + money(unitPrice.value),
        '💵 *TOTAL : ' + money(total.value) + '*',
        '💳 Paiement choisi : ' + paymentMethod.value,
        '📲 Destinataire : ' + (props.paymentNumber || 'À communiquer par le vendeur'),
        '━━━━━━━━━━━━━━━━━━',
        '👤 Client : ' + customerName.value.trim(),
        '📞 Téléphone : ' + customerPhone.value.trim(),
        '📍 Ville / quartier : ' + city.value.trim(),
        '🚚 Adresse : ' + address.value.trim(),
        '',
        hasPaymentNumber.value
            ? 'Je viens d’effectuer le paiement. Je joins la preuve de paiement à ce message.'
            : 'Je souhaite commander. Merci de me communiquer les coordonnées pour effectuer le paiement.',
        'Merci de confirmer ma commande.',
    ];
    const url = 'https://wa.me/' + shopPhone.value + '?text=' + encodeURIComponent(lines.join('\n'));
    window.open(url, '_blank', 'noopener,noreferrer');
    paymentOpen.value = false;
}

function copyPaymentNumber() {
    const number = String(props.paymentNumber ?? '').replace(/\s/g, '');
    if (!number) return;
    navigator.clipboard?.writeText(number);
}
</script>

<template>
    <Head title="T-shirts supporters — Balla Gaye 2 × Diop 2" />

    <div class="space-y-12 pb-10">
        <section class="relative isolate overflow-hidden rounded-[28px] bg-[#111714] text-white shadow-lift">
            <div class="absolute inset-0 opacity-30" style="background: radial-gradient(circle at 80% 20%, #b88b37 0, transparent 34%), radial-gradient(circle at 10% 100%, #1c7551 0, transparent 35%);"></div>
            <div class="relative grid items-center gap-8 px-6 py-10 sm:px-10 sm:py-14 lg:grid-cols-[1.05fr_.95fr]">
                <div>
                    <span class="inline-flex items-center gap-2 rounded-full border border-white/15 bg-white/5 px-3 py-1.5 text-[11px] font-extrabold uppercase tracking-[.18em] text-[#e8c77e]">
                        <span class="h-2 w-2 rounded-full bg-[#e8c77e]"></span> Collection supporters
                    </span>
                    <h1 class="mt-5 max-w-2xl font-display text-4xl font-black leading-[1.02] sm:text-6xl">
                        Le combat se vit.<br /><span class="text-[#e8c77e]">Porte tes couleurs.</span>
                    </h1>
                    <p class="mt-5 max-w-xl text-base leading-relaxed text-white/70 sm:text-lg">
                        T-shirts imprimés à l’effigie de ton lutteur préféré. Choisis ton camp, ta taille et commande en quelques secondes.
                    </p>
                    <div class="mt-7 flex flex-wrap gap-3">
                        <a href="#commander" class="inline-flex min-h-12 items-center justify-center gap-2 rounded-xl bg-[#e8c77e] px-6 font-extrabold text-[#151a16] transition hover:-translate-y-0.5 hover:bg-[#f2d99e]">
                            Choisir mon T-shirt <Icon name="arrow-down" :size="18" />
                        </a>
                        <span class="inline-flex items-center gap-2 rounded-xl border border-white/15 px-4 py-3 text-sm font-semibold text-white/75">
                            <Icon name="truck" :size="17" /> Livraison disponible
                        </span>
                    </div>
                </div>

                <div class="relative mx-auto grid w-full max-w-[470px] grid-cols-2 gap-3">
                    <div v-for="item in designs.slice(0, 2)" :key="item.id" class="rounded-2xl border border-white/10 bg-white/[.06] p-3 backdrop-blur">
                        <div class="relative grid aspect-[4/5] place-items-center overflow-hidden rounded-xl bg-gradient-to-br from-[#e6e2d8] to-[#b8b4a8]">
                            <svg viewBox="0 0 240 260" class="h-full w-full p-3 drop-shadow-2xl" aria-label="Illustration de T-shirt">
                                <path d="M72 35 96 23h48l24 12 40 22-22 48-25-13v132H79V92l-25 13-22-48z" :fill="item.tone === 'gold' ? '#20231f' : '#f2f0e9'" stroke="#111714" stroke-width="4" stroke-linejoin="round"/>
                                <path d="M96 24c4 18 44 18 48 0" fill="none" stroke="#777" stroke-width="5"/>
                                <rect x="83" y="91" width="74" height="74" rx="7" :fill="item.tone === 'gold' ? '#d2ad62' : '#1b3026'"/>
                                <text x="120" y="120" text-anchor="middle" font-size="13" font-weight="900" fill="#fff">{{ item.tag }}</text>
                                <text x="120" y="141" text-anchor="middle" font-size="8" font-weight="700" fill="#fff">SUPPORTER</text>
                            </svg>
                            <span class="absolute bottom-3 left-3 rounded-full bg-[#111714]/90 px-3 py-1 text-[10px] font-extrabold uppercase tracking-wider text-white">{{ item.id }}</span>
                        </div>
                        <p class="mt-3 text-sm font-extrabold">{{ item.title }}</p>
                        <p class="mt-1 text-xs text-white/55">Visuel de présentation</p>
                    </div>
                    <div class="absolute -bottom-4 left-1/2 -translate-x-1/2 rounded-full border border-[#e8c77e]/30 bg-[#111714] px-4 py-2 text-[10px] font-extrabold uppercase tracking-[.2em] text-[#e8c77e] shadow-xl">
                        Édition supporters
                    </div>
                </div>
            </div>
        </section>

        <section class="grid gap-4 sm:grid-cols-3">
            <div class="rounded-2xl border border-line bg-white p-5">
                <Icon name="shirt" :size="23" class="text-gold-700" />
                <h2 class="mt-3 font-extrabold">Un T-shirt à ton choix</h2>
                <p class="mt-1 text-sm leading-relaxed text-muted">Choisis le design de ton champion ou demande une personnalisation.</p>
            </div>
            <div class="rounded-2xl border border-line bg-white p-5">
                <Icon name="wallet" :size="23" class="text-gold-700" />
                <h2 class="mt-3 font-extrabold">Paiement simple</h2>
                <p class="mt-1 text-sm leading-relaxed text-muted">Règle par Wave ou Orange Money, puis envoie ta preuve sur WhatsApp.</p>
            </div>
            <div class="rounded-2xl border border-line bg-white p-5">
                <Icon name="map-pin" :size="23" class="text-gold-700" />
                <h2 class="mt-3 font-extrabold">Livraison à ton adresse</h2>
                <p class="mt-1 text-sm leading-relaxed text-muted">Indique ton quartier et ton adresse dès la commande.</p>
            </div>
        </section>

        <section id="commander" class="scroll-mt-24">
            <div class="mb-6 flex flex-wrap items-end justify-between gap-3">
                <div>
                    <span class="eyebrow">Passe ta commande</span>
                    <h2 class="mt-2 font-display text-3xl font-black sm:text-4xl">Ton T-shirt. Ton champion.</h2>
                </div>
                <div class="rounded-xl bg-gold-50 px-4 py-2 text-right">
                    <span class="block text-[10px] font-extrabold uppercase tracking-wider text-muted">Prix unitaire</span>
                    <strong class="font-display text-xl font-black text-gold-700">{{ product.price ? money(product.price) : 'À confirmer' }}</strong>
                </div>
            </div>

            <div class="grid items-start gap-6 lg:grid-cols-[1.1fr_.9fr]">
                <div class="space-y-6 rounded-3xl border border-line bg-white p-5 shadow-card sm:p-7">
                    <div>
                        <label class="label">1. Choisis ton design</label>
                        <div class="mt-3 grid gap-3 sm:grid-cols-3">
                            <button v-for="item in designs" :key="item.id" type="button"
                                class="rounded-2xl border-2 p-4 text-left transition"
                                :class="design === item.id ? 'border-gold-500 bg-gold-50 shadow-sm' : 'border-line hover:border-gold-300'"
                                :aria-pressed="design === item.id" @click="design = item.id">
                                <span class="grid h-12 w-12 place-items-center rounded-xl" :class="item.tone === 'gold' ? 'bg-[#252a24] text-[#e8c77e]' : item.tone === 'red' ? 'bg-red-50 text-red-700' : 'bg-green-50 text-green-800'">
                                    <Icon name="shirt" :size="25" />
                                </span>
                                <b class="mt-3 block text-sm">{{ item.title }}</b>
                                <small class="mt-1 block text-xs text-muted">{{ item.subtitle }}</small>
                                <span v-if="design === item.id" class="mt-3 inline-flex items-center gap-1 text-xs font-extrabold text-gold-700"><Icon name="check-circle" :size="14" /> Sélectionné</span>
                            </button>
                        </div>
                    </div>

                    <div v-if="design === 'Personnalisé'">
                        <label for="customText" class="label">Ton texte personnalisé</label>
                        <input id="customText" v-model="customText" maxlength="28" class="input mt-2" placeholder="Ex. Mon prénom ou mon slogan" />
                    </div>

                    <div class="grid gap-5 sm:grid-cols-2">
                        <div>
                            <label class="label">2. Taille</label>
                            <div class="mt-2 flex flex-wrap gap-2">
                                <button v-for="item in sizes" :key="item" type="button" class="chip" :class="{ 'chip-on': size === item }" :aria-pressed="size === item" @click="size = item">{{ item }}</button>
                            </div>
                        </div>
                        <div>
                            <label class="label">3. Quantité</label>
                            <div class="mt-2 inline-flex h-12 items-center rounded-xl border border-line">
                                <button type="button" class="grid h-12 w-12 place-items-center text-xl font-bold hover:bg-paper2" aria-label="Diminuer" @click="quantity = Math.max(1, quantity - 1)">−</button>
                                <output class="w-12 text-center font-extrabold">{{ quantity }}</output>
                                <button type="button" class="grid h-12 w-12 place-items-center text-xl font-bold hover:bg-paper2" aria-label="Augmenter" @click="quantity = Math.min(20, quantity + 1)">+</button>
                            </div>
                        </div>
                    </div>

                    <div class="border-t border-line pt-5">
                        <label class="label">4. Tes coordonnées</label>
                        <div class="mt-3 grid gap-3 sm:grid-cols-2">
                            <input v-model="customerName" class="input sm:col-span-2" autocomplete="name" placeholder="Nom et prénom" required />
                            <input v-model="customerPhone" class="input" type="tel" autocomplete="tel" placeholder="Téléphone" required />
                            <input v-model="city" class="input" placeholder="Ville / quartier" required />
                            <input v-model="address" class="input sm:col-span-2" autocomplete="street-address" placeholder="Adresse précise et point de repère pour la livraison" required />
                        </div>
                    </div>

                    <div>
                        <label class="label">5. Moyen de paiement</label>
                        <div class="mt-3 grid grid-cols-2 gap-3">
                            <button type="button" class="flex min-h-14 items-center justify-center gap-2 rounded-xl border-2 px-3 font-extrabold transition" :class="paymentMethod === 'Wave' ? 'border-[#1da9ef] bg-[#eaf7ff]' : 'border-line hover:border-[#1da9ef]'" @click="paymentMethod = 'Wave'">
                                <span class="grid h-8 w-8 place-items-center rounded-lg bg-[#1da9ef] text-sm font-black text-white">w</span> Wave
                            </button>
                            <button type="button" class="flex min-h-14 items-center justify-center gap-2 rounded-xl border-2 px-3 font-extrabold transition" :class="paymentMethod === 'Orange Money' ? 'border-[#ff7900] bg-[#fff2e8]' : 'border-line hover:border-[#ff7900]'" @click="paymentMethod = 'Orange Money'">
                                <span class="grid h-8 w-8 place-items-center rounded-lg bg-[#ff7900] text-sm font-black text-white">OM</span> Orange Money
                            </button>
                        </div>
                    </div>
                    <p v-if="error" class="rounded-xl border border-red-200 bg-red-50 p-3 text-sm font-semibold text-red-700" role="alert">{{ error }}</p>
                    <button type="button" class="btn-gold btn-block min-h-14 text-base" @click="startOrder">
                        Commander et payer <Icon name="arrow-right" :size="18" />
                    </button>
                    <p class="text-center text-xs leading-relaxed text-muted">Aucun compte à créer. Le vendeur confirme la réception du paiement avant de préparer le T-shirt.</p>
                </div>

                <aside class="space-y-4 lg:sticky lg:top-28">
                    <div class="overflow-hidden rounded-3xl bg-[#111714] p-6 text-white shadow-lift">
                        <span class="text-[10px] font-extrabold uppercase tracking-[.18em] text-[#e8c77e]">Récapitulatif</span>
                        <div class="mt-4 flex items-start justify-between gap-3">
                            <div>
                                <h3 class="font-display text-xl font-black">{{ selectedDesign.title }}</h3>
                                <p class="mt-1 text-sm text-white/60">T-shirt · Taille {{ size }}</p>
                            </div>
                            <span class="rounded-lg bg-white/10 px-2.5 py-1 text-xs font-bold">{{ quantity }} pièce{{ quantity > 1 ? 's' : '' }}</span>
                        </div>
                        <div class="my-5 border-t border-white/15"></div>
                        <div class="flex justify-between text-sm text-white/65"><span>Prix unitaire</span><span>{{ money(unitPrice) }}</span></div>
                        <div class="mt-2 flex justify-between text-sm text-white/65"><span>Quantité</span><span>× {{ quantity }}</span></div>
                        <div class="mt-5 flex items-end justify-between border-t border-white/15 pt-4">
                            <span class="font-bold">Total</span>
                            <strong class="font-display text-3xl font-black text-[#e8c77e]">{{ money(total) }}</strong>
                        </div>
                        <p class="mt-3 text-xs leading-relaxed text-white/50">Les frais de livraison seront confirmés selon ton quartier avant l’expédition.</p>
                    </div>
                    <div class="rounded-2xl border border-line bg-white p-5">
                        <h3 class="flex items-center gap-2 font-extrabold"><Icon name="shield-check" :size="19" class="text-gold-700" /> Paiement sécurisé par vérification</h3>
                        <p class="mt-2 text-sm leading-relaxed text-muted">Après le transfert, clique sur « J’ai payé ». WhatsApp s’ouvrira avec les détails de ta commande. Ajoute la capture de paiement pour que le vendeur puisse vérifier.</p>
                    </div>
                </aside>
            </div>
        </section>

        <section class="rounded-3xl bg-gold-50 p-6 sm:p-8">
            <div class="flex flex-col gap-4 sm:flex-row sm:items-center sm:justify-between">
                <div>
                    <span class="eyebrow">Une question ?</span>
                    <h2 class="mt-2 text-2xl font-black">Besoin d’un autre modèle ?</h2>
                    <p class="mt-1 text-sm text-muted">Contacte le vendeur pour une personnalisation particulière.</p>
                </div>
                <a :href="'https://wa.me/' + shopPhone" target="_blank" rel="noopener" class="btn-dark shrink-0"><Icon name="message-circle" :size="18" /> Écrire sur WhatsApp</a>
            </div>
        </section>
    </div>

    <div v-if="paymentOpen" class="fixed inset-0 z-50 flex items-end justify-center bg-black/65 p-0 backdrop-blur-sm sm:items-center sm:p-4" role="dialog" aria-modal="true" aria-labelledby="payment-title" @click.self="paymentOpen = false">
        <div class="max-h-[92vh] w-full max-w-md overflow-y-auto rounded-t-3xl bg-white p-6 shadow-2xl sm:rounded-3xl">
            <div class="flex items-start justify-between gap-4">
                <div>
                    <span class="eyebrow">Dernière étape</span>
                    <h2 id="payment-title" class="mt-2 font-display text-2xl font-black">{{ hasPaymentNumber ? 'Effectue ton paiement' : 'Finalise ta commande' }}</h2>
                </div>
                <button type="button" class="grid h-10 w-10 place-items-center rounded-full bg-paper2" aria-label="Fermer" @click="paymentOpen = false"><Icon name="x" :size="19" /></button>
            </div>
            <div class="mt-5 rounded-2xl bg-[#111714] p-5 text-white">
                <span class="text-xs font-bold uppercase tracking-wider text-white/55">Montant à envoyer</span>
                <strong class="mt-1 block font-display text-4xl font-black text-[#e8c77e]">{{ money(total) }}</strong>
                <p class="mt-2 text-sm text-white/60">{{ paymentMethod }} · {{ quantity }} T-shirt{{ quantity > 1 ? 's' : '' }}</p>
            </div>
            <div class="mt-5 rounded-2xl border border-line p-4">
                <p class="text-sm font-semibold">{{ hasPaymentNumber ? 'Envoie le montant par ' + paymentMethod + ' au numéro :' : 'Le paiement en ligne doit encore être configuré :' }}</p>
                <strong class="mt-2 block text-2xl font-black tracking-wide">{{ formattedPaymentNumber }}</strong>
                <button v-if="hasPaymentNumber" type="button" class="mt-3 inline-flex items-center gap-2 text-sm font-extrabold text-gold-700" @click="copyPaymentNumber"><Icon name="copy" :size="16" /> Copier le numéro</button>
                <p v-else class="mt-3 rounded-lg bg-amber-50 p-3 text-xs leading-relaxed text-amber-900">Le numéro de paiement n’est pas encore configuré. La boutique doit le renseigner avant d’encaisser des commandes en ligne.</p>
            </div>
            <div class="mt-5 space-y-3">
                <p class="text-xs leading-relaxed text-muted">Une fois le transfert effectué, appuie ci-dessous. WhatsApp s’ouvrira avec ton nom, ton T-shirt, le montant et l’adresse de livraison. Joins la capture du paiement.</p>
                <button type="button" class="btn-dark btn-block min-h-14" @click="sendWhatsApp"><Icon name="message-circle" :size="18" /> {{ hasPaymentNumber ? 'J’ai payé — confirmer sur WhatsApp' : 'Demander les coordonnées sur WhatsApp' }}</button>
                <button type="button" class="w-full py-2 text-sm font-semibold text-muted" @click="paymentOpen = false">Retour à ma commande</button>
            </div>
        </div>
    </div>
</template>
