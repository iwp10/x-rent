<script setup>
import { ref, computed, onMounted } from 'vue';
import { Head, Link, router, usePage } from '@inertiajs/vue3';
import MainLayout from '@/Layouts/MainLayout.vue';
import {
    Search,
    CheckCircle2,
    Clock,
    MapPin,
    Phone,
    Copy,
    Download,
    ShieldCheck,
    Car,
    HelpCircle,
    ArrowRight,
    AlertCircle,
    Calendar,
    FileText,
    Check,
    X,
    Info,
    CheckCircle
} from 'lucide-vue-next';

const props = defineProps({
    initialCode: {
        type: String,
        default: '',
    },
    activeBooking: {
        type: Object,
        required: true,
    },
    allBookings: {
        type: Array,
        default: () => [],
    },
    sampleCodes: {
        type: Array,
        default: () => [],
    },
    faqs: {
        type: Array,
        default: () => [],
    },
});

const page = usePage();

// Search Input State
const searchInput = ref(props.initialCode || (props.activeBooking ? props.activeBooking.code : ''));
const currentBooking = ref(props.activeBooking);
const isNotFound = ref(false);

// Toast Notification State
const toastMessage = ref('');
const toastTitle = ref('');
const toastType = ref('success'); // 'success' | 'info' | 'error'
const showToast = ref(false);
let toastTimer = null;

const triggerToast = (title, message, type = 'success') => {
    toastTitle.value = title;
    toastMessage.value = message;
    toastType.value = type;
    showToast.value = true;
    if (toastTimer) clearTimeout(toastTimer);
    toastTimer = setTimeout(() => {
        showToast.value = false;
    }, 4000);
};

// Check for flash success message on mount (from BookingController@store)
onMounted(() => {
    if (page.props.flash && page.props.flash.success) {
        triggerToast('Pemesanan Berhasil!', page.props.flash.success, 'success');
    }
});

// Format Rupiah
const formatRupiah = (val) => {
    if (val === undefined || val === null) return 'Rp 0';
    return new Intl.NumberFormat('id-ID', {
        style: 'currency',
        currency: 'IDR',
        maximumFractionDigits: 0,
    }).format(val);
};

// Search booking action
const handleSearch = () => {
    const query = searchInput.value.trim().toUpperCase();
    if (!query) {
        triggerToast('Perhatian', 'Silakan masukkan Kode Booking terlebih dahulu.', 'info');
        return;
    }

    const found = props.allBookings.find(
        (b) => b.code.toUpperCase() === query
    );

    if (found) {
        currentBooking.value = found;
        isNotFound.value = false;
        triggerToast(
            'Data Booking Ditemukan',
            `Menampilkan status pesanan ${found.code} (${found.vehicle.name})`,
            'success'
        );
        router.get(
            '/cek-pesanan',
            { code: found.code },
            { preserveState: true, replace: true, preserveScroll: true }
        );
    } else {
        isNotFound.value = true;
        triggerToast(
            'Kode Tidak Ditemukan',
            `Kode booking "${query}" tidak terdaftar di sistem kami. Coba klik salah satu sampel di bawah.`,
            'error'
        );
    }
};

// Quick Sample Click
const selectSampleBooking = (sampleCode) => {
    searchInput.value = sampleCode;
    const found = props.allBookings.find((b) => b.code === sampleCode);
    if (found) {
        currentBooking.value = found;
        isNotFound.value = false;
        triggerToast(
            'Sampel Dimuat',
            `Beralih ke status "${found.status_label}" untuk unit ${found.vehicle.name}`,
            'info'
        );
        router.get(
            '/cek-pesanan',
            { code: sampleCode },
            { preserveState: true, replace: true, preserveScroll: true }
        );
    }
};

// Copy Booking Code
const copyBookingCode = () => {
    if (!currentBooking.value) return;
    navigator.clipboard.writeText(currentBooking.value.code);
    triggerToast(
        'Berhasil Disalin!',
        `Kode booking ${currentBooking.value.code} telah disalin ke papan klip.`,
        'success'
    );
};

// WhatsApp Inquiry for Current Booking
const getWhatsAppInquiryUrl = () => {
    if (page.props.flash && page.props.flash.whatsapp_url) {
        return page.props.flash.whatsapp_url;
    }
    if (!currentBooking.value) return 'https://wa.me/6281288889999';
    const b = currentBooking.value;
    const msg = `Halo Admin X-RENT, saya ingin menanyakan status pesanan saya dengan Kode Booking: *${b.code}* atas nama *${b.customer_name}* untuk unit *${b.vehicle.name}*. Mohon informasinya. Terima kasih!`;
    return `https://wa.me/6281288889999?text=${encodeURIComponent(msg)}`;
};

// Status Visual Config
const statusConfig = computed(() => {
    if (!currentBooking.value) return { bg: 'bg-[#F7F5F0]', text: 'text-[#141413]', border: 'border-[#EAE5DB]' };
    const status = currentBooking.value.status;
    switch (status) {
        case 'pending':
            return {
                bg: 'bg-amber-50',
                text: 'text-amber-800',
                border: 'border-amber-200',
                dot: 'bg-amber-600',
                label: 'Menunggu Konfirmasi',
            };
        case 'confirmed':
            return {
                bg: 'bg-blue-50',
                text: 'text-blue-800',
                border: 'border-blue-200',
                dot: 'bg-blue-600',
                label: 'Pesanan Dikonfirmasi',
            };
        case 'ongoing':
            return {
                bg: 'bg-emerald-50',
                text: 'text-emerald-800',
                border: 'border-emerald-200',
                dot: 'bg-emerald-600',
                label: 'Sedang Disewa',
            };
        case 'completed':
            return {
                bg: 'bg-[#F7F5F0]',
                text: 'text-[#595752]',
                border: 'border-[#EAE5DB]',
                dot: 'bg-[#73716B]',
                label: 'Selesai & Direfund',
            };
        default:
            return {
                bg: 'bg-[#F7F5F0]',
                text: 'text-[#141413]',
                border: 'border-[#EAE5DB]',
                dot: 'bg-[#141413]',
                label: currentBooking.value.status_label,
            };
    }
});
</script>

<template>
    <Head title="Cek Status Pemesanan (Track Booking) | X-RENT" />

    <MainLayout>
        <div class="flex flex-col w-full bg-[#F7F5F0] text-[#141413] pb-24">
            <!-- BREADCRUMB & HEADER SECTION -->
            <section class="w-full bg-[#F3EFE7]/80 border-b border-[#EAE5DB] py-3.5">
                <div class="max-w-[1280px] mx-auto px-4 sm:px-6 lg:px-8">
                    <nav class="flex items-center gap-2 text-xs font-mono text-[#73716B]" aria-label="Breadcrumb">
                        <Link href="/" class="hover:text-[#141413] transition-colors">
                            Beranda
                        </Link>
                        <span class="text-[#CCC6B8]">/</span>
                        <span class="text-[#141413] font-semibold">Cek Status Pemesanan</span>
                    </nav>
                </div>
            </section>

            <!-- TRACKING HERO & SEARCH BAR -->
            <section class="w-full pt-10 pb-12 bg-gradient-to-b from-[#F3EFE7]/60 to-[#F7F5F0]">
                <div class="max-w-[1280px] mx-auto px-4 sm:px-6 lg:px-8">
                    <div class="text-center max-w-2xl mx-auto space-y-3">
                        <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-white text-[#8F6F38] border border-[#EAE5DB] text-xs font-mono font-semibold uppercase tracking-wider shadow-xs">
                            <Clock class="w-3.5 h-3.5 text-[#B38E4F]" />
                            <span>Lacak Status Sewa Real-Time</span>
                        </div>
                        <h1 class="font-serif text-3xl sm:text-5xl font-bold text-[#141413] tracking-tight">
                            Cek Status Pemesanan Armada
                        </h1>
                        <p class="text-xs sm:text-sm text-[#595752] leading-relaxed">
                            Masukkan Kode Booking Anda untuk memantau proses verifikasi berkas, persiapan unit di garasi, jadwal serah kunci, hingga status pengembalian deposit.
                        </p>
                    </div>

                    <!-- SEARCH INPUT BOX -->
                    <div class="mt-8 max-w-xl mx-auto">
                        <form @submit.prevent="handleSearch" class="relative flex items-center">
                            <Search class="absolute left-4.5 text-[#73716B] w-5 h-5 pointer-events-none" />
                            <input
                                v-model="searchInput"
                                type="text"
                                placeholder="Masukkan Kode Booking (Contoh: XR-20261014-AB12)..."
                                class="w-full pl-12 pr-36 py-4 rounded-full bg-white text-[#141413] text-xs sm:text-sm font-semibold border border-[#EAE5DB] focus:border-[#141413] focus:outline-none shadow-[0_4px_20px_rgba(20,20,19,0.06)] transition min-h-[52px]"
                            />
                            <button
                                type="submit"
                                class="absolute right-2 px-5 py-2.5 rounded-full bg-[#141413] text-[#FCFBF9] text-xs sm:text-sm font-semibold hover:bg-[#2A2927] shadow-sm transition active:scale-95 flex items-center gap-1.5 min-h-[44px] cursor-pointer"
                            >
                                <span>Lacak</span>
                                <ArrowRight class="w-4 h-4 text-[#B38E4F]" />
                            </button>
                        </form>

                        <!-- QUICK SAMPLE PILLS -->
                        <div class="mt-4 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-2.5 text-xs font-mono text-[#73716B]">
                            <span class="font-semibold flex items-center gap-1.5 shrink-0 text-[#141413]">
                                <span>Contoh Kode Tes:</span>
                            </span>
                            <div class="flex flex-wrap items-center gap-2">
                                <button
                                    v-for="sample in sampleCodes"
                                    :key="sample.code"
                                    type="button"
                                    @click="selectSampleBooking(sample.code)"
                                    class="px-3 py-1.5 rounded-full text-[11px] font-semibold transition border cursor-pointer min-h-[32px]"
                                    :class="[
                                        currentBooking?.code === sample.code && !isNotFound
                                            ? 'bg-[#141413] text-[#FCFBF9] border-[#141413] shadow-xs'
                                            : 'bg-white text-[#595752] border-[#EAE5DB] hover:border-[#141413] hover:text-[#141413]'
                                    ]"
                                    :title="`${sample.badge} (${sample.vehicle})`"
                                >
                                    {{ sample.label }}
                                </button>
                            </div>
                        </div>
                    </div>
                </div>
            </section>

            <!-- NOT FOUND STATE -->
            <section v-if="isNotFound" class="max-w-[1280px] mx-auto px-4 sm:px-6 lg:px-8 mt-6">
                <div class="max-w-xl mx-auto p-8 sm:p-10 rounded-3xl bg-white border border-rose-200 text-center space-y-4 shadow-sm">
                    <div class="w-14 h-14 rounded-2xl bg-rose-50 text-rose-600 flex items-center justify-center mx-auto">
                        <AlertCircle class="w-7 h-7" />
                    </div>
                    <h2 class="font-serif text-xl sm:text-2xl font-bold text-[#141413]">
                        Kode Booking Tidak Ditemukan
                    </h2>
                    <p class="text-xs sm:text-sm text-[#595752] leading-relaxed">
                        Kode <strong>{{ searchInput }}</strong> belum tercatat di sistem kami. Pastikan format penulisan sesuai seperti <strong>XR-20261014-AB12</strong> atau hubungi customer concierge kami jika baru saja memesan.
                    </p>
                    <div class="pt-2 flex flex-wrap items-center justify-center gap-3">
                        <button
                            type="button"
                            @click="selectSampleBooking('XR-20261014-AB12')"
                            class="px-5 py-2.5 rounded-full bg-[#141413] text-white text-xs font-semibold hover:bg-[#2A2927] transition min-h-[44px] cursor-pointer"
                        >
                            Tampilkan Contoh Aktif
                        </button>
                        <a
                            href="https://wa.me/6281288889999"
                            target="_blank"
                            rel="noopener noreferrer"
                            class="px-5 py-2.5 rounded-full bg-[#F7F5F0] text-[#141413] text-xs font-semibold border border-[#EAE5DB] hover:bg-[#EAE5DB] transition flex items-center gap-2 min-h-[44px]"
                        >
                            <Phone class="w-4 h-4 text-[#8F6F38]" />
                            <span>Bantuan WhatsApp</span>
                        </a>
                    </div>
                </div>
            </section>

            <!-- ACTIVE BOOKING RESULT CONTENT -->
            <section v-else-if="currentBooking" class="max-w-[1280px] mx-auto px-4 sm:px-6 lg:px-8 mt-4 space-y-8">
                <!-- TOP STATUS BANNER CARD -->
                <div class="rounded-3xl bg-white p-6 sm:p-8 border border-[#EAE5DB] shadow-[0_4px_24px_rgba(20,20,19,0.04)]">
                    <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-6 pb-6 border-b border-[#EAE5DB]">
                        <div class="space-y-2">
                            <div class="flex flex-wrap items-center gap-3">
                                <span class="font-mono text-xs uppercase tracking-wider text-[#73716B] font-semibold">
                                    Kode Reservasi:
                                </span>
                                <div class="inline-flex items-center gap-2 bg-[#F7F5F0] px-3.5 py-1.5 rounded-xl border border-[#EAE5DB]">
                                    <span class="font-mono text-sm sm:text-base font-bold text-[#141413] tracking-wide">
                                        {{ currentBooking.code }}
                                    </span>
                                    <button
                                        type="button"
                                        @click="copyBookingCode"
                                        class="text-[#73716B] hover:text-[#141413] transition p-1 cursor-pointer"
                                        title="Salin Kode Booking"
                                    >
                                        <Copy class="w-4 h-4" />
                                    </button>
                                </div>
                                <span class="text-xs text-[#73716B] font-mono">
                                    • Dibuat pada: {{ currentBooking.created_at }}
                                </span>
                            </div>

                            <p class="text-xs sm:text-sm text-[#595752] leading-relaxed">
                                {{ currentBooking.status_desc }}
                            </p>
                        </div>

                        <!-- Status Pill Badge -->
                        <div class="shrink-0 flex items-center gap-3">
                            <div
                                class="inline-flex items-center gap-2.5 px-4 py-2 rounded-full border text-xs sm:text-sm font-semibold shadow-xs"
                                :class="[statusConfig.bg, statusConfig.text, statusConfig.border]"
                            >
                                <span class="w-2.5 h-2.5 rounded-full" :class="[statusConfig.dot, 'animate-pulse']"></span>
                                <span>{{ currentBooking.status_label }}</span>
                            </div>
                        </div>
                    </div>

                    <!-- 4-STEP PROGRESS STEPPER -->
                    <div class="mt-8 pt-2">
                        <div class="flex items-center justify-between mb-4">
                            <h2 class="font-serif text-sm sm:text-base font-bold text-[#141413] flex items-center gap-2">
                                <CheckCircle2 class="w-4 h-4 text-[#B38E4F]" />
                                <span>Tahapan Proses Penyewaan</span>
                            </h2>
                            <span class="font-mono text-xs text-[#73716B]">
                                Langkah {{ currentBooking.step_index }} dari 4
                            </span>
                        </div>

                        <!-- Desktop & Tablet Stepper Bar -->
                        <div class="grid grid-cols-1 sm:grid-cols-4 gap-4 relative">
                            <div
                                v-for="timelineStep in currentBooking.timeline"
                                :key="timelineStep.step"
                                class="relative rounded-2xl p-4 sm:p-5 border transition-all"
                                :class="[
                                    timelineStep.status === 'completed'
                                        ? 'bg-[#F7F5F0] border-[#EAE5DB]'
                                        : timelineStep.status === 'current'
                                        ? 'bg-white border-2 border-[#141413] shadow-md ring-2 ring-[#141413]/5'
                                        : 'bg-[#F7F5F0]/50 border-[#EAE5DB]/60 opacity-60'
                                ]"
                            >
                                <div class="flex items-start gap-3.5">
                                    <!-- Step Circle Indicator -->
                                    <div
                                        class="w-9 h-9 rounded-xl flex items-center justify-center font-bold text-xs shrink-0 transition"
                                        :class="[
                                            timelineStep.status === 'completed'
                                                ? 'bg-[#141413] text-white'
                                                : timelineStep.status === 'current'
                                                ? 'bg-[#B38E4F] text-white animate-pulse'
                                                : 'bg-[#EAE5DB] text-[#73716B]'
                                        ]"
                                    >
                                        <Check v-if="timelineStep.status === 'completed'" class="w-4 h-4 text-white" />
                                        <span v-else>{{ timelineStep.step }}</span>
                                    </div>

                                    <!-- Step Details -->
                                    <div class="space-y-1 min-w-0">
                                        <div class="flex items-center gap-1.5">
                                            <span class="font-mono text-[10px] uppercase font-semibold text-[#8F6F38]">
                                                Langkah {{ timelineStep.step }}
                                            </span>
                                            <span
                                                v-if="timelineStep.status === 'current'"
                                                class="px-2 py-0.5 rounded-full bg-[#141413] text-white text-[9px] font-medium"
                                            >
                                                Aktif
                                            </span>
                                        </div>
                                        <h3 class="font-serif text-xs sm:text-sm font-bold text-[#141413] truncate">
                                            {{ timelineStep.name }}
                                        </h3>
                                        <p class="text-[11px] text-[#595752] line-clamp-2 leading-relaxed">
                                            {{ timelineStep.desc }}
                                        </p>
                                        <p class="font-mono text-[10px] font-semibold text-[#141413] pt-1">
                                            {{ timelineStep.time }}
                                        </p>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- MAIN DETAILS GRID (2 COLUMNS) -->
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
                    <!-- LEFT COLUMN: VEHICLE & RENTER SPECS (7 COLS) -->
                    <div class="lg:col-span-7 space-y-6">
                        <!-- VEHICLE INFORMATION CARD -->
                        <div class="rounded-3xl bg-white p-6 sm:p-8 border border-[#EAE5DB] shadow-[0_4px_24px_rgba(20,20,19,0.04)] space-y-5">
                            <div class="flex items-center justify-between">
                                <h3 class="font-serif text-sm sm:text-base font-bold text-[#141413] flex items-center gap-2">
                                    <Car class="w-4 h-4 text-[#B38E4F]" />
                                    <span>Unit Armada yang Dipesan</span>
                                </h3>
                                <Link
                                    :href="`/armada/${currentBooking.vehicle.slug}`"
                                    class="text-[#141413] hover:text-[#8F6F38] text-xs font-semibold flex items-center gap-1 transition"
                                >
                                    <span>Lihat Detail Unit</span>
                                    <ArrowRight class="w-3.5 h-3.5" />
                                </Link>
                            </div>

                            <div class="flex flex-col sm:flex-row items-center gap-5 p-4 rounded-2xl bg-[#F7F5F0] border border-[#EAE5DB]">
                                <img
                                    :src="currentBooking.vehicle.image"
                                    :alt="currentBooking.vehicle.name"
                                    class="w-full sm:w-36 h-28 object-cover rounded-xl shadow-xs"
                                />
                                <div class="space-y-1.5 flex-1 text-center sm:text-left w-full">
                                    <div class="flex flex-wrap items-center justify-center sm:justify-start gap-2">
                                        <span class="px-2.5 py-0.5 rounded-full bg-[#141413] text-white font-mono text-[10px] uppercase">
                                            {{ currentBooking.vehicle.type === 'mobil' ? 'Armada Mobil' : 'Armada Motor' }}
                                        </span>
                                        <span class="px-2.5 py-0.5 rounded-full bg-white text-[#141413] font-mono font-semibold text-[11px] border border-[#EAE5DB]">
                                            Plat: {{ currentBooking.vehicle.plate }}
                                        </span>
                                    </div>
                                    <h4 class="font-serif text-base sm:text-lg font-bold text-[#141413]">
                                        {{ currentBooking.vehicle.name }}
                                    </h4>
                                    <p class="text-xs text-[#595752]">
                                        Transmisi: <strong>{{ currentBooking.vehicle.transmission }}</strong> • Brand: <strong>{{ currentBooking.vehicle.brand }}</strong>
                                    </p>
                                </div>
                            </div>

                            <!-- RENTER DETAILS -->
                            <div class="pt-2 grid grid-cols-1 sm:grid-cols-2 gap-3.5 text-xs">
                                <div class="p-3.5 rounded-2xl bg-[#F7F5F0] border border-[#EAE5DB] space-y-1">
                                    <span class="text-[#73716B] font-mono text-[10px] uppercase">Nama Penyewa:</span>
                                    <p class="font-semibold text-[#141413] text-sm">{{ currentBooking.customer_name }}</p>
                                </div>
                                <div class="p-3.5 rounded-2xl bg-[#F7F5F0] border border-[#EAE5DB] space-y-1">
                                    <span class="text-[#73716B] font-mono text-[10px] uppercase">Nomor WhatsApp:</span>
                                    <p class="font-semibold text-[#141413] text-sm">{{ currentBooking.customer_phone }}</p>
                                </div>
                                <div class="p-3.5 rounded-2xl bg-[#F7F5F0] border border-[#EAE5DB] space-y-1">
                                    <span class="text-[#73716B] font-mono text-[10px] uppercase">Kategori Pelanggan:</span>
                                    <p class="font-semibold text-[#141413]">{{ currentBooking.customer_category }}</p>
                                </div>
                                <div class="p-3.5 rounded-2xl bg-[#F7F5F0] border border-[#EAE5DB] space-y-1">
                                    <span class="text-[#73716B] font-mono text-[10px] uppercase">Metode Pengambilan:</span>
                                    <p class="font-semibold text-[#8F6F38]">{{ currentBooking.pickup.label }}</p>
                                </div>
                            </div>
                        </div>

                        <!-- SCHEDULE & LOCATION DETAILS -->
                        <div class="rounded-3xl bg-white p-6 sm:p-8 border border-[#EAE5DB] shadow-[0_4px_24px_rgba(20,20,19,0.04)] space-y-5">
                            <h3 class="font-serif text-sm sm:text-base font-bold text-[#141413] flex items-center gap-2">
                                <Clock class="w-4 h-4 text-[#B38E4F]" />
                                <span>Jadwal & Lokasi Serah Terima</span>
                            </h3>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                <div class="p-4 rounded-2xl bg-[#F7F5F0] border border-[#EAE5DB] space-y-1">
                                    <div class="flex items-center gap-1.5 text-xs text-[#141413] font-semibold">
                                        <Calendar class="w-3.5 h-3.5 text-[#B38E4F]" />
                                        <span>Mulai Sewa:</span>
                                    </div>
                                    <p class="font-mono text-xs sm:text-sm font-bold text-[#141413]">
                                        {{ currentBooking.rental_period.start_datetime }}
                                    </p>
                                    <span class="text-[11px] text-[#73716B]">Durasi: {{ currentBooking.rental_period.duration_label }}</span>
                                </div>

                                <div class="p-4 rounded-2xl bg-[#F7F5F0] border border-[#EAE5DB] space-y-1">
                                    <div class="flex items-center gap-1.5 text-xs text-[#8F6F38] font-semibold">
                                        <Calendar class="w-3.5 h-3.5 text-[#8F6F38]" />
                                        <span>Pengembalian Unit:</span>
                                    </div>
                                    <p class="font-mono text-xs sm:text-sm font-bold text-[#141413]">
                                        {{ currentBooking.rental_period.end_datetime }}
                                    </p>
                                    <span class="text-[11px] text-[#73716B]">Toleransi overtime: 60 menit gratis</span>
                                </div>
                            </div>

                            <!-- Address Box -->
                            <div class="p-4 rounded-2xl bg-[#F7F5F0] border border-[#EAE5DB] space-y-2">
                                <div class="flex items-center gap-2 text-xs font-semibold text-[#141413]">
                                    <MapPin class="w-4 h-4 text-[#B38E4F]" />
                                    <span>Alamat Serah Terima Kunci:</span>
                                </div>
                                <p class="text-xs text-[#595752] leading-relaxed">
                                    {{ currentBooking.pickup.address }}
                                </p>
                                <div class="pt-1 flex items-center gap-2 text-xs font-mono text-[#141413]">
                                    <Phone class="w-3.5 h-3.5 text-[#8F6F38]" />
                                    <span class="font-semibold">{{ currentBooking.pickup.contact_person }}</span>
                                </div>
                            </div>

                            <!-- Catatan Pelanggan -->
                            <div v-if="currentBooking.notes" class="p-4 rounded-2xl bg-[#F7F5F0] text-xs text-[#595752] space-y-1 border border-[#EAE5DB]">
                                <span class="font-semibold text-[#141413]">Catatan Tambahan dari Anda:</span>
                                <p class="italic">"{{ currentBooking.notes }}"</p>
                            </div>
                        </div>
                    </div>

                    <!-- RIGHT COLUMN: FINANCIAL BREAKDOWN & ACTION CTAS (5 COLS) -->
                    <div class="lg:col-span-5 space-y-6">
                        <!-- FINANCIAL SUMMARY CARD -->
                        <div class="rounded-3xl bg-white p-6 sm:p-8 border border-[#EAE5DB] shadow-[0_4px_24px_rgba(20,20,19,0.06)] space-y-5">
                            <h3 class="font-serif text-sm sm:text-base font-bold text-[#141413] flex items-center gap-2">
                                <FileText class="w-4 h-4 text-[#B38E4F]" />
                                <span>Rincian Biaya & Pembayaran</span>
                            </h3>

                            <div class="space-y-3 font-mono text-xs text-[#595752]">
                                <div class="flex items-center justify-between pb-2.5 border-b border-[#EAE5DB]">
                                    <span>Tarif Sewa ({{ currentBooking.rental_period.duration_label }}):</span>
                                    <span class="font-semibold text-[#141413]">{{ formatRupiah(currentBooking.payment.subtotal_rent) }}</span>
                                </div>

                                <div class="flex items-center justify-between pb-2.5 border-b border-[#EAE5DB]">
                                    <span>Biaya Pengantaran Drop-Off:</span>
                                    <span class="font-semibold text-[#141413]">
                                        {{ currentBooking.payment.delivery_fee > 0 ? formatRupiah(currentBooking.payment.delivery_fee) : 'Gratis (Rp 0)' }}
                                    </span>
                                </div>

                                <div class="flex items-center justify-between pb-2.5 border-b border-[#EAE5DB]">
                                    <span class="flex items-center gap-1">
                                        <span>Deposit Jaminan (Refundable):</span>
                                        <span class="text-[#8F6F38]" title="Dikembalikan 100% saat unit kembali aman">*</span>
                                    </span>
                                    <span class="font-semibold text-[#141413]">{{ formatRupiah(currentBooking.payment.deposit_amount) }}</span>
                                </div>

                                <div class="flex items-center justify-between pb-2.5 border-b border-[#EAE5DB]">
                                    <span>Proteksi Asuransi All-Risk:</span>
                                    <span class="font-semibold text-[#8F6F38]">Termasuk (Gratis)</span>
                                </div>

                                <!-- Grand Total -->
                                <div class="pt-2 flex items-baseline justify-between text-[#141413]">
                                    <span class="font-serif text-sm font-bold">Total Nilai Sewa:</span>
                                    <span class="font-serif text-xl sm:text-2xl font-bold text-[#141413]">
                                        {{ formatRupiah(currentBooking.payment.total_payable) }}
                                    </span>
                                </div>
                            </div>

                            <!-- Payment Status Box -->
                            <div class="p-4 rounded-2xl bg-[#F7F5F0] border border-[#EAE5DB] space-y-1.5">
                                <div class="flex items-center justify-between text-xs">
                                    <span class="text-[#73716B] font-mono text-[10px] uppercase">Status Pembayaran:</span>
                                    <span
                                        class="px-2.5 py-1 rounded-full text-[11px] font-semibold"
                                        :class="currentBooking.payment.is_paid ? 'bg-emerald-50 text-emerald-800 border border-emerald-200' : 'bg-amber-50 text-amber-800 border border-amber-200'"
                                    >
                                        {{ currentBooking.payment.status }}
                                    </span>
                                </div>
                                <p class="text-[11px] text-[#595752]">
                                    Metode: {{ currentBooking.payment.method }}
                                </p>
                            </div>

                            <!-- ACTION BUTTONS -->
                            <div class="space-y-2.5 pt-2">
                                <a
                                    :href="getWhatsAppInquiryUrl()"
                                    target="_blank"
                                    rel="noopener noreferrer"
                                    class="w-full py-3.5 px-5 rounded-full bg-[#141413] text-[#FCFBF9] text-xs sm:text-sm font-semibold text-center shadow-md hover:bg-[#2A2927] transition active:scale-[0.99] flex items-center justify-center gap-2 min-h-[44px]"
                                >
                                    <Phone class="w-4 h-4 text-[#B38E4F]" />
                                    <span>Konfirmasi CS via WhatsApp</span>
                                </a>

                                <button
                                    type="button"
                                    @click="triggerToast('Mencetak Dokumen', 'Mempersiapkan bukti reservasi digital untuk diunduh...', 'info')"
                                    class="w-full py-3 px-5 rounded-full bg-[#F7F5F0] text-[#141413] text-xs font-semibold text-center hover:bg-[#EAE5DB] border border-[#EAE5DB] transition flex items-center justify-center gap-2 min-h-[44px] cursor-pointer"
                                >
                                    <Download class="w-4 h-4 text-[#73716B]" />
                                    <span>Unduh Bukti Reservasi (PDF)</span>
                                </button>
                            </div>

                            <!-- Trust Badges -->
                            <div class="pt-3 border-t border-[#EAE5DB] flex flex-col gap-2 text-[11px] text-[#73716B]">
                                <div class="flex items-center gap-2">
                                    <CheckCircle2 class="w-3.5 h-3.5 text-[#8F6F38] shrink-0" />
                                    <span>Jaminan deposit dikembalikan utuh tanpa potongan sepihak</span>
                                </div>
                                <div class="flex items-center gap-2">
                                    <ShieldCheck class="w-3.5 h-3.5 text-[#8F6F38] shrink-0" />
                                    <span>Dukungan CS Siaga 24 Jam siap membantu kebutuhan Anda</span>
                                </div>
                            </div>
                        </div>

                        <!-- FAQ BOX -->
                        <div class="rounded-3xl bg-white p-6 sm:p-8 border border-[#EAE5DB] shadow-[0_4px_24px_rgba(20,20,19,0.04)] space-y-4">
                            <h3 class="font-serif text-sm sm:text-base font-bold text-[#141413] flex items-center gap-2">
                                <HelpCircle class="w-4 h-4 text-[#B38E4F]" />
                                <span>Pertanyaan Seputar Pesanan</span>
                            </h3>

                            <div class="space-y-3">
                                <div
                                    v-for="(faq, fIdx) in faqs"
                                    :key="fIdx"
                                    class="p-4 rounded-2xl bg-[#F7F5F0] space-y-1.5 text-xs border border-[#EAE5DB]"
                                >
                                    <p class="font-semibold text-[#141413]">
                                        {{ faq.q }}
                                    </p>
                                    <p class="text-[#595752] leading-relaxed">
                                        {{ faq.a }}
                                    </p>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </section>

            <!-- NOTIFICATION TOAST CONTAINER -->
            <transition
                enter-active-class="transform transition ease-out duration-300"
                enter-from-class="translate-x-full opacity-0"
                enter-to-class="translate-x-0 opacity-100"
                leave-active-class="transition ease-in duration-200"
                leave-from-class="translate-x-0 opacity-100"
                leave-to-class="translate-x-full opacity-0"
            >
                <div
                    v-if="showToast"
                    class="fixed top-24 right-6 z-50 pointer-events-auto max-w-sm"
                >
                    <div
                        class="flex items-start gap-3 bg-white text-[#141413] p-4 rounded-2xl shadow-2xl border-l-4"
                        :class="[
                            toastType === 'success'
                                ? 'border-[#B38E4F]'
                                : toastType === 'error'
                                ? 'border-rose-500'
                                : 'border-[#141413]'
                        ]"
                    >
                        <CheckCircle
                            v-if="toastType === 'success'"
                            class="w-5 h-5 text-[#8F6F38] shrink-0 mt-0.5"
                        />
                        <AlertCircle
                            v-else-if="toastType === 'error'"
                            class="w-5 h-5 text-rose-500 shrink-0 mt-0.5"
                        />
                        <Info
                            v-else
                            class="w-5 h-5 text-[#141413] shrink-0 mt-0.5"
                        />
                        <div class="space-y-0.5 min-w-0">
                            <p class="text-xs sm:text-sm font-semibold text-[#141413]">
                                {{ toastTitle }}
                            </p>
                            <p class="text-xs text-[#595752] leading-relaxed">
                                {{ toastMessage }}
                            </p>
                        </div>
                        <button
                            type="button"
                            @click="showToast = false"
                            class="text-[#73716B] hover:text-[#141413] transition p-1 ml-auto cursor-pointer"
                        >
                            <X class="w-4 h-4" />
                        </button>
                    </div>
                </div>
            </transition>
        </div>
    </MainLayout>
</template>
