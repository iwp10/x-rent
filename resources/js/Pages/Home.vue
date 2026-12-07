<script setup>
import { ref, computed } from 'vue';
import { Head, Link, router } from '@inertiajs/vue3';
import MainLayout from '@/Layouts/MainLayout.vue';
import VehicleCard from '@/Components/VehicleCard.vue';

const props = defineProps({
    cars: {
        type: Array,
        default: () => [],
    },
    motors: {
        type: Array,
        default: () => [],
    },
    faqs: {
        type: Array,
        default: () => [],
    },
    hotline: {
        type: String,
        default: '0812-8888-9999',
    },
    garageLocations: {
        type: Array,
        default: () => [],
    },
});

// Hero Booking Form State
const bookingVehicleType = ref('mobil'); // 'mobil' | 'motor'
const serviceType = ref('lepas_kunci'); // 'lepas_kunci' | 'dengan_supir'
const selectedLocation = ref(props.garageLocations?.[0]?.name || 'Garasi Pusat Cilandak (Jakarta Selatan)');
const startDate = ref('2026-10-18');
const startTime = ref('09:00 WIB');
const endDate = ref('2026-10-20');
const endTime = ref('09:00 WIB');

// Filter States
const carFilter = ref('all'); // all, city, mpv
const motorFilter = ref('all'); // all, maxi, retro

// FAQ Open Index
const openFaqIndex = ref(0);

// Modal Detail State
const selectedDetailVehicle = ref(null);
const selectedDetailPrice = ref(0);
const selectedDetailPeriod = ref('daily');

// Featured Vehicle Carousel State for Hero Floating Card
const activeFeaturedIndex = ref(0);

const featuredVehicles = computed(() => {
    const list = [];
    if (props.cars && props.cars.length > 0) {
        list.push(...props.cars.slice(0, 3));
    }
    if (props.motors && props.motors.length > 0) {
        list.push(...props.motors.slice(0, 2));
    }
    return list;
});

const currentFeatured = computed(() => {
    if (!featuredVehicles.value.length) return null;
    return featuredVehicles.value[activeFeaturedIndex.value % featuredVehicles.value.length];
});

const nextFeatured = () => {
    if (featuredVehicles.value.length > 0) {
        activeFeaturedIndex.value = (activeFeaturedIndex.value + 1) % featuredVehicles.value.length;
    }
};

const prevFeatured = () => {
    if (featuredVehicles.value.length > 0) {
        activeFeaturedIndex.value = (activeFeaturedIndex.value - 1 + featuredVehicles.value.length) % featuredVehicles.value.length;
    }
};

const filteredCars = computed(() => {
    if (carFilter.value === 'all') return props.cars;
    if (carFilter.value === 'city') {
        return props.cars.filter((c) => c.slug.includes('brio') || (c.category && c.category.slug && c.category.slug.includes('city')));
    }
    if (carFilter.value === 'mpv') {
        return props.cars.filter((c) => !c.slug.includes('brio'));
    }
    return props.cars;
});

const filteredMotors = computed(() => {
    if (motorFilter.value === 'all') return props.motors;
    if (motorFilter.value === 'maxi') {
        return props.motors.filter((m) => m.slug.includes('nmax') || m.slug.includes('pcx') || m.slug.includes('vario'));
    }
    if (motorFilter.value === 'retro') {
        return props.motors.filter((m) => m.slug.includes('scoopy') || m.slug.includes('retro'));
    }
    return props.motors;
});

const handleSearchVehicles = (e) => {
    e.preventDefault();
    const typeParam = bookingVehicleType.value === 'motor' ? 'motor' : 'mobil';
    router.visit('/katalog', {
        data: {
            type: typeParam,
            lokasi: selectedLocation.value,
            mulai: startDate.value,
            selesai: endDate.value,
        },
    });
};

const openDetailModal = (vehicle, price, period) => {
    selectedDetailVehicle.value = vehicle;
    selectedDetailPrice.value = price;
    selectedDetailPeriod.value = period;
};

const closeDetailModal = () => {
    selectedDetailVehicle.value = null;
};

const toggleFaq = (index) => {
    openFaqIndex.value = openFaqIndex.value === index ? null : index;
};

const formatRupiah = (val) => {
    return new Intl.NumberFormat('id-ID', {
        style: 'currency',
        currency: 'IDR',
        maximumFractionDigits: 0,
    }).format(val || 0);
};

const getHeroWhatsAppSearchUrl = () => {
    const vType = bookingVehicleType.value === 'motor' ? 'Motor' : 'Mobil';
    const sType = serviceType.value === 'dengan_supir' ? 'Dengan Supir' : 'Lepas Kunci';
    const text = encodeURIComponent(
        `Halo Concierge X-RENT, saya ingin cek ketersediaan armada *${vType}* (${sType}) untuk jadwal:\nLokasi: *${selectedLocation.value}*\nMulai: *${startDate.value} (${startTime.value})*\nSelesai: *${endDate.value} (${endTime.value})*\nMohon informasi ketersediaan unitnya.`
    );
    return `https://wa.me/6281288889999?text=${text}`;
};
</script>

<template>
    <Head title="X-RENT - Layanan Rental Mobil & Motor Premium Jakarta" />

    <MainLayout>
        <!-- Floating Left Navigation Dock (Inspired by Reference Design) -->
        <aside
            class="hidden 2xl:flex fixed left-8 top-1/2 -translate-y-1/2 z-40 flex-col items-center gap-3 p-2.5 rounded-full bg-white/85 backdrop-blur-xl border border-white/70 shadow-[0_16px_36px_rgba(20,20,19,0.08)]"
            aria-label="Quick Navigation Dock"
        >
            <Link
                href="/"
                class="w-11 h-11 rounded-full bg-[#141413] text-white flex items-center justify-center hover:bg-black transition-all shadow-xs"
                title="Beranda"
            >
                <span class="material-symbols-outlined text-[20px]">home</span>
            </Link>

            <Link
                href="/katalog"
                class="w-11 h-11 rounded-full text-[#4A4742] hover:text-[#141413] hover:bg-[#EFECE4] flex items-center justify-center transition-colors"
                title="Katalog Lengkap"
            >
                <span class="material-symbols-outlined text-[20px]">grid_view</span>
            </Link>

            <Link
                href="/armada-mobil"
                class="w-11 h-11 rounded-full text-[#4A4742] hover:text-[#141413] hover:bg-[#EFECE4] flex items-center justify-center transition-colors"
                title="Armada Mobil"
            >
                <span class="material-symbols-outlined text-[20px]">directions_car</span>
            </Link>

            <Link
                href="/armada-motor"
                class="w-11 h-11 rounded-full text-[#4A4742] hover:text-[#141413] hover:bg-[#EFECE4] flex items-center justify-center transition-colors"
                title="Armada Motor"
            >
                <span class="material-symbols-outlined text-[20px]">two_wheeler</span>
            </Link>

            <Link
                href="/cek-pesanan"
                class="w-11 h-11 rounded-full text-[#4A4742] hover:text-[#141413] hover:bg-[#EFECE4] flex items-center justify-center transition-colors"
                title="Lacak Booking"
            >
                <span class="material-symbols-outlined text-[20px]">receipt_long</span>
            </Link>

            <a
                href="#lokasi"
                class="w-11 h-11 rounded-full text-[#4A4742] hover:text-[#141413] hover:bg-[#EFECE4] flex items-center justify-center transition-colors"
                title="Titik Garasi"
            >
                <span class="material-symbols-outlined text-[20px]">pin_drop</span>
            </a>

            <div class="w-6 h-px bg-[#D9D2C3] my-1"></div>

            <a
                href="#syarat"
                class="flex flex-col items-center justify-center gap-0.5 text-[10px] text-[#524E48] hover:text-[#141413] py-2 px-1 font-semibold"
                title="Ketentuan Layanan"
            >
                <span class="material-symbols-outlined text-[18px]">verified</span>
                <span>Panduan</span>
            </a>
        </aside>

        <div class="flex flex-col w-full max-w-[1400px] mx-auto px-4 sm:px-6 lg:px-8">
            <!-- HERO SECTION: CINEMATIC LANDSCAPE & FLOATING GLASS PANELS (Reference Acuan) -->
            <section class="relative w-full rounded-3xl sm:rounded-[36px] overflow-hidden bg-[#1E1E1C] border border-[#EAE5DB] shadow-[0_24px_64px_rgba(20,20,19,0.09)] mt-2 sm:mt-4">
                <!-- Background Cinematic Image with Natural Atmospheric Lighting -->
                <div class="relative w-full min-h-[640px] sm:min-h-[700px] lg:min-h-[760px] flex flex-col justify-between p-6 sm:p-10 lg:p-14">
                    <img
                        src="https://images.unsplash.com/photo-1503376780353-7e6692767b70?auto=format&fit=crop&w=2200&q=85"
                        alt="X-RENT Premium Automotive Landscape"
                        class="absolute inset-0 w-full h-full object-cover object-center scale-105"
                        loading="eager"
                    />

                    <!-- Natural Vignette & Soft Gradient Scrim for WCAG AA Contrast -->
                    <div class="absolute inset-0 bg-gradient-to-r from-[#141413]/90 via-[#141413]/60 to-transparent"></div>
                    <div class="absolute inset-0 bg-gradient-to-t from-[#141413]/95 via-transparent to-[#141413]/30"></div>

                    <!-- Hero Top Content (Asymmetric Editorial Composition) -->
                    <div class="relative z-10 grid grid-cols-1 lg:grid-cols-12 gap-8 items-start pt-6 sm:pt-8">
                        <!-- Headline & Subheadline (Editorial Display Typography) -->
                        <div class="lg:col-span-8 flex flex-col items-start max-w-2xl text-white">
                            <!-- Category Eyebrow -->
                            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-white/10 backdrop-blur-md border border-white/20 mb-5">
                                <span class="w-1.5 h-1.5 rounded-full bg-[#DFC8A5]"></span>
                                <span class="text-[10px] sm:text-[11px] font-bold tracking-[0.22em] text-[#FAF8F5] uppercase">
                                    Premium Automotive Fleet · Jabodetabek
                                </span>
                            </div>

                            <!-- Editorial Display Headline -->
                            <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-white leading-[1.12]">
                                Your Journey,<br />
                                <span class="italic font-normal text-[#EADEC9]">Your Way.</span>
                            </h1>

                            <p class="mt-4 sm:mt-5 text-sm sm:text-base text-[#D9D2C3] leading-relaxed max-w-xl font-normal">
                                Nikmati kebebasan berkendara dengan armada mobil dan motor terawat. Tersedia opsi lepas kunci 24 jam dengan verifikasi cepat, serta layanan supir berpengalaman untuk kenyamanan mobilitas Anda.
                            </p>

                            <!-- CTAs Row -->
                            <div class="mt-8 flex flex-wrap items-center gap-3.5 sm:gap-4">
                                <Link
                                    href="/katalog"
                                    class="inline-flex items-center gap-2.5 px-6 sm:px-7 py-3 sm:py-3.5 rounded-full bg-[#FAF8F5] text-[#141413] hover:bg-white text-xs sm:text-sm font-bold tracking-wide transition shadow-lg active:scale-95 group focus:outline-none focus-visible:ring-2 focus-visible:ring-[#B38E4F]"
                                >
                                    <span>Jelajahi Armada</span>
                                    <span class="w-6 h-6 rounded-full bg-[#141413] text-white flex items-center justify-center text-xs group-hover:translate-x-0.5 transition-transform">
                                        →
                                    </span>
                                </Link>

                                <a
                                    href="#syarat"
                                    class="inline-flex items-center gap-2 px-5 sm:px-6 py-3 sm:py-3.5 rounded-full bg-white/15 hover:bg-white/25 text-white backdrop-blur-md text-xs sm:text-sm font-semibold transition border border-white/25 active:scale-95 focus:outline-none focus-visible:ring-2 focus-visible:ring-white"
                                >
                                    <span class="material-symbols-outlined text-[18px] text-[#EADEC9]">play_circle</span>
                                    <span>Panduan Layanan</span>
                                </a>
                            </div>
                        </div>

                        <!-- Top Right Editorial Column (Brand Values) -->
                        <div class="hidden lg:flex lg:col-span-4 flex-col items-end text-right text-white/80 space-y-1">
                            <span class="text-[10px] font-bold tracking-[0.25em] uppercase text-[#DFC8A5]">
                                Standar Armada
                            </span>
                            <span class="text-xs font-medium tracking-wider text-white">
                                KONDISI PRIMA
                            </span>
                            <span class="text-xs font-medium tracking-wider text-white/80">
                                ASURANSI ALL-RISK
                            </span>
                            <span class="text-xs font-medium tracking-wider text-white/80">
                                SERAH TERIMA HIGIENIS
                            </span>
                            <span class="text-xs font-medium tracking-wider text-white/80">
                                SIAGA 24 JAM
                            </span>
                        </div>
                    </div>

                    <!-- Bottom Floating Panels (Inspired directly by Reference Image bottom panels) -->
                    <div class="relative z-10 mt-12 sm:mt-16 pt-6 grid grid-cols-1 md:grid-cols-12 gap-4 lg:gap-6 items-end">
                        <!-- Panel 1: Featured Vehicle Card (Bottom Left Floating Glass Panel) -->
                        <div class="md:col-span-6 lg:col-span-5 bg-white/90 backdrop-blur-xl border border-white/70 rounded-3xl p-4 sm:p-5 shadow-2xl transition hover:bg-white">
                            <div class="flex items-center justify-between pb-3 border-b border-[#EAE5DB]">
                                <span class="text-[10px] font-bold tracking-widest uppercase text-[#6E6A63]">
                                    Unit Pilihan
                                </span>
                                <span class="text-[11px] font-mono font-bold text-[#141413]">
                                    0{{ (activeFeaturedIndex % (featuredVehicles.length || 1)) + 1 }} / 0{{ featuredVehicles.length || 1 }}
                                </span>
                            </div>

                            <div v-if="currentFeatured" class="mt-3.5 flex gap-3.5 sm:gap-4 items-center">
                                <div class="w-24 h-20 sm:w-28 sm:h-24 rounded-2xl overflow-hidden bg-[#EFECE4] shrink-0 border border-black/5">
                                    <img
                                        :src="currentFeatured.image"
                                        :alt="currentFeatured.name"
                                        class="w-full h-full object-cover"
                                    />
                                </div>
                                <div class="flex flex-col justify-between flex-1 min-w-0">
                                    <div>
                                        <span class="text-[10px] uppercase font-bold text-[#B38E4F] tracking-wider block truncate">
                                            {{ currentFeatured.category_label || currentFeatured.type }}
                                        </span>
                                        <h4 class="font-serif text-sm sm:text-base font-bold text-[#141413] truncate mt-0.5">
                                            {{ currentFeatured.name }}
                                        </h4>
                                        <p class="text-[11px] text-[#6E6A63] line-clamp-1 mt-0.5 font-normal">
                                            {{ currentFeatured.subtitle || 'Unit prima, AC sejuk, audio bluetooth jernih.' }}
                                        </p>
                                    </div>

                                    <div class="mt-2 flex items-center justify-between">
                                        <span class="text-xs font-bold text-[#141413]">
                                            {{ formatRupiah(currentFeatured.price_daily) }}<span class="text-[10px] text-[#6E6A63] font-normal">/hari</span>
                                        </span>
                                        <Link
                                            :href="`/armada/${currentFeatured.slug || currentFeatured.id}`"
                                            class="text-[11px] font-bold text-[#141413] hover:text-[#B38E4F] transition flex items-center gap-1"
                                        >
                                            <span>Detail</span>
                                            <span>→</span>
                                        </Link>
                                    </div>
                                </div>
                            </div>

                            <!-- Carousel Controls (Slider indicators and Next/Prev buttons) -->
                            <div class="mt-4 pt-3 border-t border-[#EAE5DB] flex items-center justify-between">
                                <div class="flex items-center gap-1.5">
                                    <span
                                        v-for="(v, vIdx) in featuredVehicles"
                                        :key="vIdx"
                                        class="h-1.5 rounded-full transition-all duration-300"
                                        :class="[
                                            activeFeaturedIndex % featuredVehicles.length === vIdx
                                                ? 'w-5 bg-[#141413]'
                                                : 'w-1.5 bg-[#D9D2C3]'
                                        ]"
                                    ></span>
                                </div>
                                <div class="flex items-center gap-1.5">
                                    <button
                                        type="button"
                                        @click="prevFeatured"
                                        class="w-7 h-7 rounded-full bg-[#EFECE4] hover:bg-[#D9D2C3] text-[#141413] flex items-center justify-center transition active:scale-95"
                                        aria-label="Unit Sebelumnya"
                                    >
                                        <span class="material-symbols-outlined text-[15px]">chevron_left</span>
                                    </button>
                                    <button
                                        type="button"
                                        @click="nextFeatured"
                                        class="w-7 h-7 rounded-full bg-[#141413] hover:bg-black text-white flex items-center justify-center transition active:scale-95"
                                        aria-label="Unit Berikutnya"
                                    >
                                        <span class="material-symbols-outlined text-[15px]">chevron_right</span>
                                    </button>
                                </div>
                            </div>
                        </div>

                        <!-- Panel 2: Real Operational Facts (Bottom Center Floating Glass Panel) -->
                        <div class="md:col-span-6 lg:col-span-4 bg-white/80 backdrop-blur-xl border border-white/60 rounded-3xl p-5 shadow-2xl flex items-center justify-around text-center">
                            <div class="px-2">
                                <span class="material-symbols-outlined text-[20px] text-[#B38E4F] block mx-auto mb-1">directions_car</span>
                                <div class="font-serif text-xl sm:text-2xl font-bold text-[#141413]">11+ Unit</div>
                                <div class="text-[10px] text-[#6E6A63] font-medium mt-0.5">Armada Siap Jalan</div>
                            </div>
                            <div class="h-10 w-px bg-[#D9D2C3]"></div>
                            <div class="px-2">
                                <span class="material-symbols-outlined text-[20px] text-[#B38E4F] block mx-auto mb-1">location_on</span>
                                <div class="font-serif text-xl sm:text-2xl font-bold text-[#141413]">4 Hub</div>
                                <div class="text-[10px] text-[#6E6A63] font-medium mt-0.5">Garasi Strategis</div>
                            </div>
                            <div class="h-10 w-px bg-[#D9D2C3]"></div>
                            <div class="px-2">
                                <span class="material-symbols-outlined text-[20px] text-[#B38E4F] block mx-auto mb-1">verified_user</span>
                                <div class="font-serif text-xl sm:text-2xl font-bold text-[#141413]">100%</div>
                                <div class="text-[10px] text-[#6E6A63] font-medium mt-0.5">Proteksi Asuransi</div>
                            </div>
                        </div>

                        <!-- Panel 3: Dark Accent Card / Quick Concierge (Bottom Right Floating Panel) -->
                        <div class="md:col-span-12 lg:col-span-3 bg-[#141413]/90 backdrop-blur-xl border border-white/15 rounded-3xl p-5 text-white shadow-2xl flex flex-col justify-between">
                            <div class="flex items-center justify-between">
                                <div class="w-8 h-8 rounded-full bg-[#262523] text-[#DFC8A5] flex items-center justify-center">
                                    <span class="material-symbols-outlined text-[17px]">support_agent</span>
                                </div>
                                <a
                                    :href="getHeroWhatsAppSearchUrl()"
                                    target="_blank"
                                    rel="noopener noreferrer"
                                    class="w-8 h-8 rounded-full bg-white/15 hover:bg-white text-white hover:text-[#141413] flex items-center justify-center transition active:scale-95"
                                    title="Hubungi WhatsApp"
                                    aria-label="Hubungi WhatsApp"
                                >
                                    <span class="text-xs font-bold">↗</span>
                                </a>
                            </div>

                            <div class="mt-4">
                                <h4 class="font-serif text-base font-bold text-[#FAF8F5]">
                                    Layanan Concierge
                                </h4>
                                <p class="text-[11px] text-[#D9D2C3] leading-relaxed mt-1">
                                    Konsultasikan kebutuhan rute perjalanan Anda. Tim kami standby 24 jam untuk verifikasi instan.
                                </p>
                            </div>
                        </div>
                    </div>
                </div>
            </section>

            <!-- SECTION: FLOATING BOOKING & SEARCH CONSOLE -->
            <section class="relative z-20 -mt-6 sm:-mt-8 w-full max-w-5xl mx-auto px-2">
                <div class="bg-white/95 backdrop-blur-2xl rounded-3xl sm:rounded-full p-4 sm:p-5 border border-[#EAE5DB] shadow-[0_20px_45px_rgba(20,20,19,0.08)]">
                    <form @submit="handleSearchVehicles" class="flex flex-col lg:flex-row items-stretch lg:items-center gap-3 sm:gap-4">
                        <!-- Mode Segment Switcher -->
                        <div class="flex rounded-full bg-[#EFECE4] p-1 shrink-0">
                            <button
                                type="button"
                                @click="bookingVehicleType = 'mobil'"
                                class="flex items-center gap-1.5 px-4 py-2 rounded-full text-xs font-bold transition focus:outline-none focus-visible:ring-2 focus-visible:ring-[#B38E4F]"
                                :class="[
                                    bookingVehicleType === 'mobil'
                                        ? 'bg-[#141413] text-white shadow-xs'
                                        : 'text-[#524E48] hover:text-[#141413]'
                                ]"
                            >
                                <span class="material-symbols-outlined text-[16px]">directions_car</span>
                                <span>Mobil</span>
                            </button>
                            <button
                                type="button"
                                @click="bookingVehicleType = 'motor'"
                                class="flex items-center gap-1.5 px-4 py-2 rounded-full text-xs font-bold transition focus:outline-none focus-visible:ring-2 focus-visible:ring-[#B38E4F]"
                                :class="[
                                    bookingVehicleType === 'motor'
                                        ? 'bg-[#141413] text-white shadow-xs'
                                        : 'text-[#524E48] hover:text-[#141413]'
                                ]"
                            >
                                <span class="material-symbols-outlined text-[16px]">two_wheeler</span>
                                <span>Motor</span>
                            </button>
                        </div>

                        <!-- Driver Option Pill Toggle -->
                        <div class="flex items-center gap-1 bg-[#F7F5F0] rounded-full px-3 py-1.5 border border-[#EAE5DB] shrink-0 text-xs">
                            <label class="cursor-pointer flex items-center gap-1.5 text-xs font-semibold text-[#141413]">
                                <input
                                    v-model="serviceType"
                                    type="radio"
                                    value="lepas_kunci"
                                    class="text-[#141413] focus:ring-0"
                                />
                                <span>Lepas Kunci</span>
                            </label>
                            <span class="text-[#D9D2C3] mx-1">|</span>
                            <label class="cursor-pointer flex items-center gap-1.5 text-xs font-semibold text-[#141413]">
                                <input
                                    v-model="serviceType"
                                    type="radio"
                                    value="dengan_supir"
                                    class="text-[#141413] focus:ring-0"
                                />
                                <span>Dengan Supir</span>
                            </label>
                        </div>

                        <!-- Location Select Dropdown -->
                        <div class="flex-1 relative">
                            <span class="material-symbols-outlined absolute left-3.5 top-1/2 -translate-y-1/2 text-[#B38E4F] text-[18px]">
                                pin_drop
                            </span>
                            <select
                                v-model="selectedLocation"
                                class="w-full appearance-none rounded-full bg-[#F7F5F0] py-2.5 pl-9 pr-8 text-xs font-medium text-[#141413] border border-[#EAE5DB] focus:outline-none focus:ring-2 focus:ring-[#B38E4F]"
                                aria-label="Pilih Lokasi Garasi"
                            >
                                <option
                                    v-for="loc in garageLocations"
                                    :key="loc.id"
                                    :value="loc.name"
                                >
                                    {{ loc.name }}
                                </option>
                            </select>
                            <span class="material-symbols-outlined absolute right-3 top-1/2 -translate-y-1/2 text-[#878278] pointer-events-none text-[16px]">
                                expand_more
                            </span>
                        </div>

                        <!-- Date Start Input -->
                        <div class="relative shrink-0">
                            <input
                                v-model="startDate"
                                type="date"
                                class="rounded-full bg-[#F7F5F0] py-2.5 px-4 text-xs font-medium text-[#141413] border border-[#EAE5DB] focus:outline-none focus:ring-2 focus:ring-[#B38E4F]"
                                aria-label="Tanggal Mulai Sewa"
                            />
                        </div>

                        <!-- Action Button -->
                        <button
                            type="submit"
                            class="px-6 py-2.5 rounded-full bg-[#141413] hover:bg-black text-white text-xs font-bold tracking-wide transition shadow-sm active:scale-95 flex items-center justify-center gap-2 shrink-0 focus:outline-none focus-visible:ring-2 focus-visible:ring-[#B38E4F]"
                        >
                            <span class="material-symbols-outlined text-[17px]">search</span>
                            <span>Cari Unit</span>
                        </button>
                    </form>
                </div>
            </section>

            <!-- SECTION: ARMADA MOBIL UNGGULAN -->
            <section id="armada-mobil" class="w-full py-16 sm:py-20 scroll-mt-24">
                <div class="flex flex-col md:flex-row md:items-end md:justify-between gap-6 pb-8 border-b border-[#EAE5DB]">
                    <div>
                        <span class="text-xs uppercase tracking-widest text-[#B38E4F] font-bold block mb-1">
                            Koleksi Roda Empat
                        </span>
                        <h2 class="font-serif text-2xl sm:text-3xl lg:text-4xl font-bold text-[#141413]">
                            Armada Mobil Siap Jalan
                        </h2>
                        <p class="text-xs sm:text-sm text-[#524E48] mt-1.5 max-w-xl">
                            Seluruh unit menjalani inspeksi mekanis 40 titik serta pembersihan kabin secara menyeluruh sebelum diserahterimakan.
                        </p>
                    </div>

                    <!-- Filter Chips -->
                    <div class="flex flex-wrap items-center gap-2">
                        <button
                            type="button"
                            @click="carFilter = 'all'"
                            class="rounded-full px-4 py-2 text-xs font-semibold transition focus:outline-none focus-visible:ring-2 focus-visible:ring-[#B38E4F]"
                            :class="[
                                carFilter === 'all'
                                    ? 'bg-[#141413] text-white shadow-xs'
                                    : 'bg-white text-[#4A4742] hover:bg-[#EFECE4] border border-[#EAE5DB]'
                            ]"
                        >
                            Semua Mobil
                        </button>
                        <button
                            type="button"
                            @click="carFilter = 'city'"
                            class="rounded-full px-4 py-2 text-xs font-semibold transition focus:outline-none focus-visible:ring-2 focus-visible:ring-[#B38E4F]"
                            :class="[
                                carFilter === 'city'
                                    ? 'bg-[#141413] text-white shadow-xs'
                                    : 'bg-white text-[#4A4742] hover:bg-[#EFECE4] border border-[#EAE5DB]'
                            ]"
                        >
                            City Car
                        </button>
                        <button
                            type="button"
                            @click="carFilter = 'mpv'"
                            class="rounded-full px-4 py-2 text-xs font-semibold transition focus:outline-none focus-visible:ring-2 focus-visible:ring-[#B38E4F]"
                            :class="[
                                carFilter === 'mpv'
                                    ? 'bg-[#141413] text-white shadow-xs'
                                    : 'bg-white text-[#4A4742] hover:bg-[#EFECE4] border border-[#EAE5DB]'
                            ]"
                        >
                            Family MPV & Hybrid
                        </button>
                    </div>
                </div>

                <!-- Cars Grid -->
                <div class="mt-10 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
                    <VehicleCard
                        v-for="car in filteredCars"
                        :key="car.id"
                        :vehicle="car"
                        @open-detail="openDetailModal"
                    />
                </div>

                <!-- Editorial Weekly Promo Banner -->
                <div class="mt-12 rounded-3xl bg-[#141413] text-white p-8 sm:p-10 border border-white/10 shadow-xl flex flex-col md:flex-row items-start md:items-center justify-between gap-6">
                    <div class="space-y-2">
                        <span class="px-3 py-1 rounded-full bg-white/10 text-[#DFC8A5] text-[11px] font-bold tracking-wider uppercase border border-white/15">
                            Penawaran Spesial
                        </span>
                        <h3 class="font-serif text-xl sm:text-2xl font-bold text-[#FAF8F5]">
                            Sewa 5 Hari, Nikmati Tambahan 1 Hari Tanpa Biaya
                        </h3>
                        <p class="text-xs sm:text-sm text-[#D9D2C3] max-w-xl leading-relaxed">
                            Berlaku untuk rental unit Avanza, Xpander, dan Innova Zenix. Cocok untuk perjalanan dinas maupun agenda liburan keluarga Anda.
                        </p>
                    </div>

                    <a
                        href="https://wa.me/6281288889999?text=Halo%20X-RENT,%20saya%20tertarik%20dengan%20Promo%20Mingguan%20Sewa%205%20Hari%20Gratis%201%20Hari"
                        target="_blank"
                        rel="noopener noreferrer"
                        class="px-6 py-3.5 rounded-full bg-[#FAF8F5] text-[#141413] hover:bg-white text-xs font-bold tracking-wide transition shadow-sm shrink-0 active:scale-95"
                    >
                        Konsultasi via WhatsApp
                    </a>
                </div>
            </section>

            <!-- SECTION: ARMADA MOTOR PILIHAN -->
            <section id="armada-motor" class="w-full py-16 sm:py-20 scroll-mt-24 border-t border-[#EAE5DB]">
                <div class="flex flex-col md:flex-row md:items-end md:justify-between gap-6 pb-8 border-b border-[#EAE5DB]">
                    <div>
                        <span class="text-xs uppercase tracking-widest text-[#B38E4F] font-bold block mb-1">
                            Mobilitas Roda Dua
                        </span>
                        <h2 class="font-serif text-2xl sm:text-3xl lg:text-4xl font-bold text-[#141413]">
                            Armada Motor Matic & Gaya Hidup
                        </h2>
                        <p class="text-xs sm:text-sm text-[#524E48] mt-1.5 max-w-xl">
                            Setiap sewa motor dilengkapi 2 buah Helm SNI higienis, 2 jas hujan tebal, serta holder smartphone anti-air di stang tanpa biaya tambahan.
                        </p>
                    </div>

                    <!-- Motor Filter Chips -->
                    <div class="flex flex-wrap items-center gap-2">
                        <button
                            type="button"
                            @click="motorFilter = 'all'"
                            class="rounded-full px-4 py-2 text-xs font-semibold transition focus:outline-none focus-visible:ring-2 focus-visible:ring-[#B38E4F]"
                            :class="[
                                motorFilter === 'all'
                                    ? 'bg-[#141413] text-white shadow-xs'
                                    : 'bg-white text-[#4A4742] hover:bg-[#EFECE4] border border-[#EAE5DB]'
                            ]"
                        >
                            Semua Motor
                        </button>
                        <button
                            type="button"
                            @click="motorFilter = 'maxi'"
                            class="rounded-full px-4 py-2 text-xs font-semibold transition focus:outline-none focus-visible:ring-2 focus-visible:ring-[#B38E4F]"
                            :class="[
                                motorFilter === 'maxi'
                                    ? 'bg-[#141413] text-white shadow-xs'
                                    : 'bg-white text-[#4A4742] hover:bg-[#EFECE4] border border-[#EAE5DB]'
                            ]"
                        >
                            Maxi Scooter
                        </button>
                        <button
                            type="button"
                            @click="motorFilter = 'retro'"
                            class="rounded-full px-4 py-2 text-xs font-semibold transition focus:outline-none focus-visible:ring-2 focus-visible:ring-[#B38E4F]"
                            :class="[
                                motorFilter === 'retro'
                                    ? 'bg-[#141413] text-white shadow-xs'
                                    : 'bg-white text-[#4A4742] hover:bg-[#EFECE4] border border-[#EAE5DB]'
                            ]"
                        >
                            Retro & Sport
                        </button>
                    </div>
                </div>

                <!-- Motors Grid -->
                <div class="mt-10 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
                    <VehicleCard
                        v-for="motor in filteredMotors"
                        :key="motor.id"
                        :vehicle="motor"
                        @open-detail="openDetailModal"
                    />
                </div>
            </section>

            <!-- SECTION: STANDAR LAYANAN & KEUNGGULAN (4 Editorial Pillars) -->
            <section class="w-full py-16 sm:py-20 border-t border-[#EAE5DB]">
                <div class="text-center max-w-2xl mx-auto mb-14">
                    <span class="text-xs uppercase tracking-widest text-[#B38E4F] font-bold block mb-1">
                        Keamanan & Presisi
                    </span>
                    <h2 class="font-serif text-2xl sm:text-3xl lg:text-4xl font-bold text-[#141413]">
                        Standar Layanan X-RENT
                    </h2>
                    <p class="text-xs sm:text-sm text-[#524E48] mt-2 leading-relaxed">
                        Komitmen penuh pada keselamatan, transparansi tarif tanpa biaya tersembunyi, dan kenyamanan waktu perjalanan Anda.
                    </p>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
                    <!-- Pillar 1 -->
                    <div class="rounded-3xl bg-white p-7 border border-[#EAE5DB] shadow-xs flex flex-col justify-between">
                        <div>
                            <div class="w-12 h-12 rounded-2xl bg-[#F7F5F0] text-[#141413] flex items-center justify-center mb-5 border border-[#EAE5DB]">
                                <span class="material-symbols-outlined text-2xl">build_circle</span>
                            </div>
                            <h3 class="font-serif text-base font-bold text-[#141413] mb-2">Inspeksi 40 Titik</h3>
                            <p class="text-xs text-[#524E48] leading-relaxed">
                                Pengecekan ketebalan rem, tekanan ban, oli mesin, dan pendingin kabin dilakukan secara berkala sebelum serah terima unit.
                            </p>
                        </div>
                    </div>

                    <!-- Pillar 2 -->
                    <div class="rounded-3xl bg-white p-7 border border-[#EAE5DB] shadow-xs flex flex-col justify-between">
                        <div>
                            <div class="w-12 h-12 rounded-2xl bg-[#F7F5F0] text-[#141413] flex items-center justify-center mb-5 border border-[#EAE5DB]">
                                <span class="material-symbols-outlined text-2xl">verified_user</span>
                            </div>
                            <h3 class="font-serif text-base font-bold text-[#141413] mb-2">Proteksi All-Risk</h3>
                            <p class="text-xs text-[#524E48] leading-relaxed">
                                Seluruh armada kami telah dilindungi asuransi resmi dari potensi risiko di perjalanan tanpa beban premi tersembunyi.
                            </p>
                        </div>
                    </div>

                    <!-- Pillar 3 -->
                    <div class="rounded-3xl bg-white p-7 border border-[#EAE5DB] shadow-xs flex flex-col justify-between">
                        <div>
                            <div class="w-12 h-12 rounded-2xl bg-[#F7F5F0] text-[#141413] flex items-center justify-center mb-5 border border-[#EAE5DB]">
                                <span class="material-symbols-outlined text-2xl">support_agent</span>
                            </div>
                            <h3 class="font-serif text-base font-bold text-[#141413] mb-2">Roadside Siaga 24 Jam</h3>
                            <p class="text-xs text-[#524E48] leading-relaxed">
                                Bantuan teknis darurat tersedia nonstop untuk memastikan perjalanan dinas maupun liburan Anda tetap aman dan lancar.
                            </p>
                        </div>
                    </div>

                    <!-- Pillar 4 -->
                    <div class="rounded-3xl bg-white p-7 border border-[#EAE5DB] shadow-xs flex flex-col justify-between">
                        <div>
                            <div class="w-12 h-12 rounded-2xl bg-[#F7F5F0] text-[#141413] flex items-center justify-center mb-5 border border-[#EAE5DB]">
                                <span class="material-symbols-outlined text-2xl">local_shipping</span>
                            </div>
                            <h3 class="font-serif text-base font-bold text-[#141413] mb-2">Antar-Jemput Tepat Waktu</h3>
                            <p class="text-xs text-[#524E48] leading-relaxed">
                                Layanan serah terima langsung di Terminal Bandara Soetta, Stasiun Gambir, hotel, maupun alamat tempat tinggal Anda.
                            </p>
                        </div>
                    </div>
                </div>
            </section>

            <!-- SECTION: KETENTUAN & SYARAT SEWA -->
            <section id="syarat" class="w-full py-16 sm:py-20 border-t border-[#EAE5DB] scroll-mt-24">
                <div class="text-center max-w-2xl mx-auto mb-14">
                    <span class="text-xs uppercase tracking-widest text-[#B38E4F] font-bold block mb-1">
                        Prosedur Jelas
                    </span>
                    <h2 class="font-serif text-2xl sm:text-3xl lg:text-4xl font-bold text-[#141413]">
                        Persyaratan Sewa Kendaraan
                    </h2>
                    <p class="text-xs sm:text-sm text-[#524E48] mt-2">
                        Verifikasi data ringkas melalui WhatsApp. Kami tidak menahan dokumen asli berharga milik Anda.
                    </p>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                    <!-- Motor -->
                    <div class="rounded-3xl bg-white p-7 border border-[#EAE5DB] shadow-xs space-y-5">
                        <div class="flex items-center gap-3.5">
                            <div class="w-10 h-10 rounded-full bg-[#141413] text-white flex items-center justify-center">
                                <span class="material-symbols-outlined text-[20px]">two_wheeler</span>
                            </div>
                            <div>
                                <h3 class="font-serif font-bold text-sm text-[#141413]">Rental Motor</h3>
                                <span class="text-[11px] text-[#B38E4F] font-semibold">Khusus Lepas Kunci</span>
                            </div>
                        </div>

                        <ul class="space-y-3 text-xs text-[#524E48]">
                            <li class="flex items-start gap-2.5">
                                <span class="material-symbols-outlined text-[16px] text-[#141413] shrink-0 mt-0.5">check</span>
                                <span>E-KTP asli penyewa yang masih berlaku</span>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <span class="material-symbols-outlined text-[16px] text-[#141413] shrink-0 mt-0.5">check</span>
                                <span>SIM C aktif resmi dari Kepolisian RI</span>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <span class="material-symbols-outlined text-[16px] text-[#141413] shrink-0 mt-0.5">check</span>
                                <span>Bukti tiket perjalanan, ID Karyawan, atau akun media sosial aktif</span>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <span class="material-symbols-outlined text-[16px] text-[#141413] shrink-0 mt-0.5">check</span>
                                <span>Deposit jaminan ringan (Rp 50.000, dikembalikan penuh setelah sewa)</span>
                            </li>
                        </ul>
                    </div>

                    <!-- Mobil Lepas Kunci -->
                    <div class="rounded-3xl bg-white p-7 border border-[#EAE5DB] shadow-xs space-y-5">
                        <div class="flex items-center gap-3.5">
                            <div class="w-10 h-10 rounded-full bg-[#141413] text-white flex items-center justify-center">
                                <span class="material-symbols-outlined text-[20px]">directions_car</span>
                            </div>
                            <div>
                                <h3 class="font-serif font-bold text-sm text-[#141413]">Mobil Lepas Kunci</h3>
                                <span class="text-[11px] text-[#B38E4F] font-semibold">Self-Drive 24 Jam</span>
                            </div>
                        </div>

                        <ul class="space-y-3 text-xs text-[#524E48]">
                            <li class="flex items-start gap-2.5">
                                <span class="material-symbols-outlined text-[16px] text-[#141413] shrink-0 mt-0.5">check</span>
                                <span>E-KTP asli penyewa & kartu identitas pendukung</span>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <span class="material-symbols-outlined text-[16px] text-[#141413] shrink-0 mt-0.5">check</span>
                                <span>SIM A aktif yang sah</span>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <span class="material-symbols-outlined text-[16px] text-[#141413] shrink-0 mt-0.5">check</span>
                                <span>Akun media sosial aktif untuk verifikasi identitas</span>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <span class="material-symbols-outlined text-[16px] text-[#141413] shrink-0 mt-0.5">check</span>
                                <span>Deposit jaminan unit (Rp 200.000, refundable 100% saat serah terima)</span>
                            </li>
                        </ul>
                    </div>

                    <!-- Mobil Supir -->
                    <div class="rounded-3xl bg-white p-7 border border-[#EAE5DB] shadow-xs space-y-5">
                        <div class="flex items-center gap-3.5">
                            <div class="w-10 h-10 rounded-full bg-[#141413] text-white flex items-center justify-center">
                                <span class="material-symbols-outlined text-[20px]">person</span>
                            </div>
                            <div>
                                <h3 class="font-serif font-bold text-sm text-[#141413]">Mobil Dengan Supir</h3>
                                <span class="text-[11px] text-[#B38E4F] font-semibold">Kenyamanan Eksekutif</span>
                            </div>
                        </div>

                        <ul class="space-y-3 text-xs text-[#524E48]">
                            <li class="flex items-start gap-2.5">
                                <span class="material-symbols-outlined text-[16px] text-[#141413] shrink-0 mt-0.5">check</span>
                                <span>Cukup E-KTP atau identitas pemesan utama</span>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <span class="material-symbols-outlined text-[16px] text-[#141413] shrink-0 mt-0.5">check</span>
                                <span>Informasi jadwal dan titik penjemputan</span>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <span class="material-symbols-outlined text-[16px] text-[#141413] shrink-0 mt-0.5">check</span>
                                <span>Tanpa deposit jaminan unit</span>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <span class="material-symbols-outlined text-[16px] text-[#141413] shrink-0 mt-0.5">check</span>
                                <span>Supir rapi, ramah, dan berpengalaman rute dalam maupun luar kota</span>
                            </li>
                        </ul>
                    </div>
                </div>
            </section>

            <!-- SECTION: JARINGAN HUB GARASI & TITIK SERAH TERIMA -->
            <section id="lokasi" class="w-full py-16 sm:py-20 border-t border-[#EAE5DB] scroll-mt-24">
                <div class="flex flex-col md:flex-row md:items-end md:justify-between gap-6 mb-12 pb-6 border-b border-[#EAE5DB]">
                    <div>
                        <span class="text-xs uppercase tracking-widest text-[#B38E4F] font-bold block mb-1">
                            Akses Strategis
                        </span>
                        <h2 class="font-serif text-2xl sm:text-3xl lg:text-4xl font-bold text-[#141413]">
                            Jaringan Garasi & Titik Pengambilan
                        </h2>
                        <p class="text-xs sm:text-sm text-[#524E48] mt-1.5 max-w-xl">
                            Ambil langsung di garasi pusat kami atau manfaatkan layanan antar-jemput ke bandara, stasiun, hotel, dan alamat rumah Anda.
                        </p>
                    </div>

                    <div class="flex items-center gap-2 text-xs font-semibold text-[#141413] bg-white px-4 py-2.5 rounded-full border border-[#EAE5DB] shadow-xs">
                        <span class="w-2 h-2 rounded-full bg-[#15803D]"></span>
                        <span>Koordinasi Serah Terima 24 Jam Siaga</span>
                    </div>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                    <div
                        v-for="loc in garageLocations"
                        :key="loc.id"
                        class="rounded-3xl bg-white p-7 border border-[#EAE5DB] shadow-xs hover:shadow-md transition-all flex flex-col justify-between"
                    >
                        <div class="space-y-4">
                            <div class="flex items-start justify-between gap-3">
                                <div>
                                    <h3 class="font-serif text-base sm:text-lg font-bold text-[#141413]">
                                        {{ loc.name }}
                                    </h3>
                                    <span class="inline-block mt-1 px-3 py-0.5 rounded-full bg-[#F7F5F0] text-[11px] font-semibold text-[#B38E4F] border border-[#EAE5DB]">
                                        {{ loc.badge }}
                                    </span>
                                </div>
                                <div class="w-10 h-10 rounded-full bg-[#F7F5F0] text-[#141413] flex items-center justify-center shrink-0 border border-[#EAE5DB]">
                                    <span class="material-symbols-outlined text-[20px]">location_on</span>
                                </div>
                            </div>

                            <div class="space-y-2 text-xs text-[#524E48] pt-2 border-t border-[#F7F5F0]">
                                <p class="flex items-start gap-2">
                                    <span class="material-symbols-outlined text-[16px] text-[#B38E4F] shrink-0 mt-0.5">pin_drop</span>
                                    <span class="font-medium text-[#141413]">{{ loc.address }}</span>
                                </p>
                                <p class="flex items-center gap-2">
                                    <span class="material-symbols-outlined text-[16px] text-[#878278] shrink-0">schedule</span>
                                    <span>{{ loc.hours }}</span>
                                </p>
                                <p v-if="loc.notes" class="p-3 bg-[#F7F5F0] rounded-2xl text-[11.5px] leading-relaxed text-[#524E48] mt-2">
                                    {{ loc.notes }}
                                </p>
                            </div>

                            <!-- Features List -->
                            <div v-if="loc.features" class="flex flex-wrap gap-1.5 pt-1">
                                <span
                                    v-for="(feat, fIdx) in loc.features"
                                    :key="fIdx"
                                    class="px-2.5 py-1 rounded-full bg-[#F7F5F0] text-[11px] text-[#524E48] font-medium border border-[#EAE5DB]"
                                >
                                    {{ feat }}
                                </span>
                            </div>
                        </div>

                        <div class="mt-6 pt-4 border-t border-[#EAE5DB] flex items-center gap-3">
                            <a
                                :href="`https://wa.me/6281288889999?text=${encodeURIComponent('Halo X-RENT, saya ingin sewa unit dengan titik penjemputan di ' + loc.name)}`"
                                target="_blank"
                                rel="noopener noreferrer"
                                class="flex-1 inline-flex items-center justify-center gap-2 rounded-full bg-[#141413] text-white py-2.5 px-4 text-xs font-bold hover:bg-black transition active:scale-95 text-center"
                            >
                                <span class="material-symbols-outlined text-[16px]">chat</span>
                                <span>Reservasi di Sini via WA</span>
                            </a>

                            <a
                                :href="`https://maps.google.com/?q=${encodeURIComponent(loc.name + ' ' + loc.address)}`"
                                target="_blank"
                                rel="noopener noreferrer"
                                class="inline-flex items-center justify-center gap-1.5 rounded-full bg-[#F7F5F0] text-[#141413] hover:bg-[#EAE5DB] py-2.5 px-4 text-xs font-semibold border border-[#EAE5DB] transition"
                                title="Petunjuk Arah Google Maps"
                            >
                                <span class="material-symbols-outlined text-[16px]">map</span>
                                <span>Peta</span>
                            </a>
                        </div>
                    </div>
                </div>
            </section>

            <!-- SECTION: PUSAT BANTUAN & FAQ -->
            <section id="faq" class="w-full py-16 sm:py-20 border-t border-[#EAE5DB] scroll-mt-24">
                <div class="max-w-3xl mx-auto">
                    <div class="text-center mb-12">
                        <span class="text-xs uppercase tracking-widest text-[#B38E4F] font-bold block mb-1">
                            Informasi Lengkap
                        </span>
                        <h2 class="font-serif text-2xl sm:text-3xl lg:text-4xl font-bold text-[#141413]">
                            Pertanyaan yang Sering Diajukan
                        </h2>
                    </div>

                    <div class="space-y-3">
                        <div
                            v-for="(faq, idx) in faqs"
                            :key="idx"
                            class="rounded-3xl bg-white border border-[#EAE5DB] overflow-hidden transition-all shadow-xs"
                        >
                            <button
                                type="button"
                                @click="toggleFaq(idx)"
                                class="w-full flex items-center justify-between p-5 text-left text-xs sm:text-sm font-bold text-[#141413] hover:text-[#B38E4F] transition focus:outline-none focus-visible:ring-2 focus-visible:ring-[#B38E4F]"
                            >
                                <span class="flex items-center gap-3">
                                    <span class="w-6 h-6 rounded-full bg-[#F7F5F0] text-[11px] font-bold text-[#141413] flex items-center justify-center shrink-0 border border-[#EAE5DB]">
                                        {{ idx + 1 }}
                                    </span>
                                    <span>{{ faq.q }}</span>
                                </span>
                                <span
                                    class="material-symbols-outlined text-[#878278] transition-transform duration-200"
                                    :class="openFaqIndex === idx ? 'rotate-180 text-[#141413]' : ''"
                                >
                                    expand_more
                                </span>
                            </button>

                            <div
                                v-show="openFaqIndex === idx"
                                class="px-5 pb-5 pt-0 text-xs text-[#524E48] leading-relaxed border-t border-[#F7F5F0] mt-1"
                            >
                                <p class="pt-3.5">{{ faq.a }}</p>
                            </div>
                        </div>
                    </div>
                </div>
            </section>
        </div>

        <!-- MODAL DETAIL UNIT -->
        <div
            v-if="selectedDetailVehicle"
            class="fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/60 backdrop-blur-sm"
            @click.self="closeDetailModal"
        >
            <div class="relative w-full max-w-lg rounded-3xl bg-white p-6 sm:p-7 shadow-2xl border border-[#EAE5DB] max-h-[90vh] overflow-y-auto">
                <button
                    type="button"
                    @click="closeDetailModal"
                    class="absolute top-4 right-4 w-9 h-9 rounded-full bg-[#F7F5F0] hover:bg-[#EAE5DB] flex items-center justify-center text-[#141413] transition"
                    aria-label="Tutup Modal"
                >
                    ✕
                </button>

                <div class="relative h-48 sm:h-52 rounded-2xl overflow-hidden bg-[#EFECE4] mb-5">
                    <img :src="selectedDetailVehicle.image" :alt="selectedDetailVehicle.name" class="w-full h-full object-cover" />
                    <span class="absolute top-3 left-3 rounded-full bg-[#141413] px-3 py-1 text-[11px] text-white font-bold tracking-wider uppercase">
                        {{ selectedDetailVehicle.category_label || selectedDetailVehicle.type }}
                    </span>
                </div>

                <div class="flex items-center justify-between">
                    <div>
                        <h3 class="font-serif text-xl font-bold text-[#141413]">
                            {{ selectedDetailVehicle.name }}
                        </h3>
                        <p class="text-xs text-[#6E6A63] mt-0.5">
                            Tahun {{ selectedDetailVehicle.year }} · Opsi: {{ selectedDetailVehicle.driver_option || 'Lepas Kunci' }}
                        </p>
                    </div>
                    <span class="font-serif text-lg font-bold text-[#141413]">
                        {{ formatRupiah(selectedDetailPrice) }}
                    </span>
                </div>

                <!-- Features List -->
                <div class="mt-5 pt-4 border-t border-[#EAE5DB]">
                    <p class="text-xs font-bold text-[#141413] mb-2.5">Fasilitas & Kelengkapan Termasuk:</p>
                    <ul class="grid grid-cols-2 gap-2 text-xs text-[#524E48]">
                        <li
                            v-for="(feat, fIdx) in selectedDetailVehicle.features"
                            :key="fIdx"
                            class="flex items-center gap-1.5"
                        >
                            <span class="material-symbols-outlined text-[16px] text-[#B38E4F]">check</span>
                            <span>{{ feat }}</span>
                        </li>
                    </ul>
                </div>

                <div class="mt-6 flex items-center gap-3">
                    <button
                        type="button"
                        @click="closeDetailModal"
                        class="flex-1 py-3 rounded-full bg-[#F7F5F0] text-xs font-bold text-[#141413] hover:bg-[#EAE5DB] transition"
                    >
                        Tutup
                    </button>
                    <a
                        :href="`https://wa.me/6281288889999?text=${encodeURIComponent('Halo X-RENT, saya ingin sewa unit ' + selectedDetailVehicle.name)}`"
                        target="_blank"
                        rel="noopener noreferrer"
                        class="flex-1 py-3 rounded-full bg-[#141413] text-xs font-bold text-white text-center hover:bg-black shadow-sm transition active:scale-95"
                    >
                        Reservasi via WhatsApp
                    </a>
                </div>
            </div>
        </div>
    </MainLayout>
</template>
