<script setup>
import { ref, computed } from 'vue';
import { Head, Link, router } from '@inertiajs/vue3';
import MainLayout from '@/Layouts/MainLayout.vue';
import VehicleCard from '@/Components/VehicleCard.vue';
import {
    ShieldCheck,
    CheckCircle2,
    Clock,
    ArrowRight,
    Phone,
    FileText,
    Check,
    Compass,
    Fuel,
    Gauge,
    Users,
    Award
} from 'lucide-vue-next';

const props = defineProps({
    vehicle: {
        type: Object,
        required: true,
    },
    relatedVehicles: {
        type: Array,
        default: () => [],
    },
});

// Interactive Gallery Active Image
const activeImageIndex = ref(0);
const galleryImages = computed(() => {
    if (props.vehicle.gallery && props.vehicle.gallery.length > 0) {
        return props.vehicle.gallery;
    }
    return [props.vehicle.image];
});

const currentDisplayImage = computed(() => {
    return galleryImages.value[activeImageIndex.value] || props.vehicle.image;
});

// Reactive Calculator States
const durationPeriod = ref('daily'); // 'daily' | 'weekly' | 'monthly'
const durationCount = ref(1); // Stepper count (1, 2, 3...)
const pickupMethod = ref('garage'); // 'garage' (Rp 0) | 'delivery' (+Rp 25.000)

// Online Booking Form States
const formFullName = ref('');
const formWhatsapp = ref('');
const formCategory = ref('wisatawan'); // 'mahasiswa' | 'wisatawan' | 'pekerja' | 'umum'
const formStartDate = ref(new Date(Date.now() + 86400000).toISOString().split('T')[0]);
const formStartTime = ref('09:00 WIB');
const formNotes = ref('');
const showBookingSuccessModal = ref(false);

// Reactive Price Computations
const unitPrice = computed(() => {
    if (!props.vehicle.prices) return props.vehicle.price_daily || 0;
    return props.vehicle.prices[durationPeriod.value] || props.vehicle.prices.daily || props.vehicle.price_daily || 0;
});

const pickupFee = computed(() => {
    return pickupMethod.value === 'delivery' ? 25000 : 0;
});

const subtotalDurationPrice = computed(() => {
    return unitPrice.value * Math.max(1, durationCount.value);
});

const totalCalculatedPrice = computed(() => {
    return subtotalDurationPrice.value + pickupFee.value;
});

const durationPeriodLabel = computed(() => {
    switch (durationPeriod.value) {
        case 'weekly':
            return 'Minggu';
        case 'monthly':
            return 'Bulan';
        default:
            return 'Hari';
    }
});

const formatRupiah = (val) => {
    return new Intl.NumberFormat('id-ID', {
        style: 'currency',
        currency: 'IDR',
        maximumFractionDigits: 0,
    }).format(val || 0);
};

// Stepper Handlers
const incrementDuration = () => {
    durationCount.value++;
};

const decrementDuration = () => {
    if (durationCount.value > 1) {
        durationCount.value--;
    }
};

// WhatsApp Direct URL with Pre-filled Calculator & Form Breakdown
const getWhatsAppBookingUrl = () => {
    const custCategoryLabel = {
        mahasiswa: 'Mahasiswa / Pelajar',
        wisatawan: 'Wisatawan / Liburan',
        pekerja: 'Pekerja / Dinas Kantor',
        umum: 'Pelanggan Umum',
    }[formCategory.value] || 'Umum';

    const pickupLabel = pickupMethod.value === 'delivery'
        ? 'Layanan Antar Drop-Off ke Lokasi (+Rp 25.000)'
        : 'Ambil Sendiri di Garasi Pusat (Gratis)';

    let message = `*FORM PEMESANAN KENDARAAN X-RENT*\n`;
    message += `----------------------------------------\n`;
    message += `*Unit:* ${props.vehicle.name}\n`;
    message += `*Kategori:* ${props.vehicle.category_label || props.vehicle.type}\n`;
    message += `*Transmisi:* ${props.vehicle.transmission_label || 'Matic'}\n`;
    message += `*Status:* ${props.vehicle.status_label || (props.vehicle.is_available ? 'Tersedia' : 'Sedang Disewa')}\n\n`;

    message += `*RINCIAN SEWA & ESTIMASI:*\n`;
    message += `- Durasi: ${durationCount.value} ${durationPeriodLabel.value} (${formatRupiah(unitPrice.value)} / ${durationPeriodLabel.value})\n`;
    message += `- Subtotal Sewa: ${formatRupiah(subtotalDurationPrice.value)}\n`;
    message += `- Pengambilan: ${pickupLabel}\n`;
    message += `- Proteksi Asuransi: Termasuk All-Risk\n`;
    message += `*TOTAL BIAYA ESTIMASI: ${formatRupiah(totalCalculatedPrice.value)}*\n\n`;

    message += `*DATA PEMESAN:*\n`;
    message += `- Nama Lengkap: ${formFullName.value || '-'}\n`;
    message += `- No. WhatsApp: ${formWhatsapp.value || '-'}\n`;
    message += `- Kategori Pelanggan: ${custCategoryLabel}\n`;
    message += `- Tanggal Mulai: ${formStartDate.value} (${formStartTime.value})\n`;
    if (formNotes.value) {
        message += `- Catatan / Alamat Antar: ${formNotes.value}\n`;
    }
    message += `----------------------------------------\n`;
    message += `Mohon konfirmasi ketersediaan unit dan proses verifikasi berkas saya. Terima kasih.`;

    return `https://wa.me/6281288889999?text=${encodeURIComponent(message)}`;
};

const isSubmitting = ref(false);

const handleOnlineBookingSubmit = (e) => {
    e.preventDefault();
    if (!formFullName.value.trim() || !formWhatsapp.value.trim()) {
        alert('Mohon lengkapi Nama Lengkap dan Nomor WhatsApp Anda.');
        return;
    }

    isSubmitting.value = true;
    router.post('/booking', {
        vehicle_id: props.vehicle.id,
        vehicle_slug: props.vehicle.slug,
        vehicle_name: props.vehicle.name,
        customer_name: formFullName.value,
        customer_phone: formWhatsapp.value,
        customer_category: formCategory.value,
        start_date: `${formStartDate.value} ${formStartTime.value}`,
        duration_type: durationPeriod.value,
        duration_count: durationCount.value,
        pickup_option: pickupMethod.value,
        notes: formNotes.value,
    }, {
        onFinish: () => {
            isSubmitting.value = false;
        },
    });
};
</script>

<template>
    <Head :title="`${vehicle.name} - Tarif & Spesifikasi Rental | X-RENT`" />

    <MainLayout>
        <div class="flex flex-col w-full bg-[#F7F5F0] text-[#141413]">
            <!-- BREADCRUMBS & TOP BAR -->
            <section class="w-full bg-[#F3EFE7]/80 border-b border-[#EAE5DB] py-3.5">
                <div class="max-w-[1280px] mx-auto px-4 sm:px-6 lg:px-8">
                    <nav class="flex items-center gap-2 text-xs font-mono text-[#73716B]" aria-label="Breadcrumb">
                        <Link href="/" class="hover:text-[#141413] transition-colors flex items-center gap-1.5">
                            <span>Beranda</span>
                        </Link>
                        <span class="text-[#CCC6B8]">/</span>
                        <Link href="/katalog" class="hover:text-[#141413] transition-colors">
                            Katalog Armada
                        </Link>
                        <span class="text-[#CCC6B8]">/</span>
                        <span class="text-[#141413] font-semibold truncate max-w-xs">{{ vehicle.name }}</span>
                    </nav>
                </div>
            </section>

            <!-- MAIN DETAIL & CALCULATOR CONTENT -->
            <section class="w-full py-8 lg:py-14">
                <div class="max-w-[1280px] mx-auto px-4 sm:px-6 lg:px-8">
                    <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 lg:gap-12 items-start">
                        
                        <!-- LEFT COLUMN: Vehicle Details, Multi-angle Gallery, Specs, and Requirements -->
                        <div class="lg:col-span-7 flex flex-col gap-8">
                            
                            <!-- Vehicle Gallery Card -->
                            <div class="rounded-3xl bg-white p-4 sm:p-6 border border-[#EAE5DB] shadow-[0_4px_24px_rgba(20,20,19,0.04)] flex flex-col gap-4">
                                <!-- Main Big Photo Stage -->
                                <div class="relative h-64 sm:h-80 md:h-[420px] w-full rounded-2xl overflow-hidden bg-[#141413]">
                                    <img
                                        :src="currentDisplayImage"
                                        :alt="vehicle.name"
                                        class="h-full w-full object-cover transition-all duration-500 hover:scale-[1.02]"
                                    />

                                    <!-- Top Left Category & Brand Badge -->
                                    <div class="absolute left-4 top-4 flex flex-wrap items-center gap-2">
                                        <span class="rounded-full bg-[#141413]/90 text-[#FCFBF9] px-3.5 py-1.5 text-xs font-medium tracking-wide shadow-sm backdrop-blur-md">
                                            {{ vehicle.category_label || vehicle.category }}
                                        </span>
                                        <span
                                            v-if="vehicle.badge"
                                            class="rounded-full bg-white/95 text-[#141413] px-3 py-1.5 text-xs font-semibold backdrop-blur-md shadow-sm border border-[#EAE5DB]"
                                        >
                                            {{ vehicle.badge }}
                                        </span>
                                    </div>

                                    <!-- Top Right Availability Status Badge -->
                                    <div
                                        class="absolute right-4 top-4 flex items-center gap-2 rounded-full px-3.5 py-1.5 backdrop-blur-md shadow-sm text-xs font-semibold"
                                        :class="[
                                            vehicle.status === 'available' || (vehicle.status === undefined && vehicle.is_available)
                                                ? 'bg-white/95 text-emerald-800 border border-emerald-200'
                                                : vehicle.status === 'maintenance'
                                                ? 'bg-white/95 text-rose-800 border border-rose-200'
                                                : 'bg-white/95 text-amber-800 border border-amber-200'
                                        ]"
                                    >
                                        <span
                                            class="h-2 w-2 rounded-full"
                                            :class="[
                                                vehicle.status === 'available' || (vehicle.status === undefined && vehicle.is_available)
                                                    ? 'bg-emerald-600 animate-pulse'
                                                    : vehicle.status === 'maintenance'
                                                    ? 'bg-rose-600'
                                                    : 'bg-amber-600'
                                            ]"
                                        ></span>
                                        <span class="font-medium">
                                            {{ vehicle.status_label || (vehicle.is_available ? 'Tersedia' : 'Sedang Disewa') }}
                                        </span>
                                    </div>

                                    <!-- Bottom Driver Option Pill -->
                                    <div class="absolute bottom-4 left-4">
                                        <span class="rounded-xl bg-[#141413]/85 text-white/90 px-3.5 py-2 font-mono text-xs backdrop-blur-md border border-white/10">
                                            {{ vehicle.driver_option || 'Lepas Kunci' }} • {{ vehicle.transmission_label || 'Matic' }}
                                        </span>
                                    </div>
                                </div>

                                <!-- 4-Angle Thumbnail Selector Grid -->
                                <div class="grid grid-cols-4 gap-3">
                                    <button
                                        v-for="(img, idx) in galleryImages"
                                        :key="idx"
                                        type="button"
                                        @click="activeImageIndex = idx"
                                        class="relative h-20 sm:h-24 rounded-xl overflow-hidden border-2 transition-all cursor-pointer focus:outline-none"
                                        :class="[
                                            activeImageIndex === idx
                                                ? 'border-[#B38E4F] ring-2 ring-[#B38E4F]/20 scale-[1.02]'
                                                : 'border-[#EAE5DB] hover:border-[#B38E4F]/60 opacity-80 hover:opacity-100'
                                        ]"
                                    >
                                        <img :src="img" :alt="`${vehicle.name} Sudut ${idx + 1}`" class="w-full h-full object-cover" />
                                        <span class="absolute bottom-1 right-1 rounded bg-[#141413]/70 text-[10px] text-white px-1.5 py-0.5 font-mono">
                                            Foto {{ idx + 1 }}
                                        </span>
                                    </button>
                                </div>
                            </div>

                            <!-- Vehicle Title & Headline Overview -->
                            <div class="rounded-3xl bg-white p-6 sm:p-8 border border-[#EAE5DB] shadow-[0_4px_24px_rgba(20,20,19,0.04)] space-y-5">
                                <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3">
                                    <div>
                                        <span class="font-mono text-xs uppercase tracking-wider text-[#B38E4F] font-semibold">
                                            {{ vehicle.brand }} • Tahun {{ vehicle.year }}
                                        </span>
                                        <h1 class="font-serif text-2xl sm:text-4xl font-bold text-[#141413] tracking-tight mt-1">
                                            {{ vehicle.name }}
                                        </h1>
                                    </div>
                                    <div class="flex items-center gap-2">
                                        <span class="rounded-full bg-[#F3EFE7] px-3.5 py-1.5 text-xs font-semibold text-[#141413] border border-[#EAE5DB]">
                                            Transmisi: {{ vehicle.transmission_label || 'Matic' }}
                                        </span>
                                    </div>
                                </div>

                                <p v-if="vehicle.subtitle" class="text-sm sm:text-base text-[#595752] leading-relaxed">
                                    {{ vehicle.subtitle }}
                                </p>

                                <!-- Telemetry Spec Matrix Grid (4 Columns) -->
                                <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 pt-4 border-t border-[#EAE5DB]">
                                    <div
                                        v-for="(spec, sIdx) in vehicle.specs"
                                        :key="sIdx"
                                        class="flex items-center gap-3 rounded-2xl bg-[#F7F5F0] p-3.5 border border-[#EAE5DB]"
                                    >
                                        <div class="w-9 h-9 rounded-xl bg-white flex items-center justify-center text-[#B38E4F] border border-[#EAE5DB] shrink-0">
                                            <Gauge v-if="spec.icon === 'speed' || spec.icon === 'settings'" class="w-4 h-4" />
                                            <Users v-else-if="spec.icon === 'airline_seat_recline_normal' || spec.icon === 'group'" class="w-4 h-4" />
                                            <Fuel v-else-if="spec.icon === 'local_gas_station' || spec.icon === 'fuel'" class="w-4 h-4" />
                                            <Compass v-else class="w-4 h-4" />
                                        </div>
                                        <div class="flex flex-col min-w-0">
                                            <span class="text-xs font-semibold text-[#141413] truncate">{{ spec.label }}</span>
                                            <span class="font-mono text-[10px] text-[#73716B]">Spesifikasi</span>
                                        </div>
                                    </div>
                                </div>
                            </div>

                            <!-- Vehicle Condition & Maintenance Standards -->
                            <div class="rounded-3xl bg-white p-6 sm:p-8 border border-[#EAE5DB] shadow-[0_4px_24px_rgba(20,20,19,0.04)] space-y-5">
                                <div class="flex items-center gap-3">
                                    <div class="w-10 h-10 rounded-2xl bg-[#B38E4F]/10 text-[#8F6F38] flex items-center justify-center">
                                        <ShieldCheck class="w-5 h-5" />
                                    </div>
                                    <div>
                                        <h2 class="font-serif text-lg sm:text-xl font-bold text-[#141413]">
                                            Standar Perawatan & Kebersihan Unit
                                        </h2>
                                        <p class="font-mono text-xs text-[#73716B]">
                                            Inspeksi teknis menyeluruh sebelum kunci diserahterimakan
                                        </p>
                                    </div>
                                </div>

                                <div class="bg-[#F7F5F0] rounded-2xl p-4 sm:p-5 text-xs sm:text-sm text-[#595752] leading-relaxed border border-[#EAE5DB]">
                                    <p>{{ vehicle.condition_notes || 'Unit dalam kondisi prima 100%, servis berkala rutin dealer resmi Astra/Yamaha, ban tubeless baru, kampas rem tebal, body mulus, dan siap pakai jarak jauh maupun dalam kota.' }}</p>
                                </div>

                                <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 pt-2 text-xs text-[#595752]">
                                    <div class="flex items-center gap-2">
                                        <CheckCircle2 class="w-4 h-4 text-[#8F6F38] shrink-0" />
                                        <span>Inspeksi 40 Titik Mesin</span>
                                    </div>
                                    <div class="flex items-center gap-2">
                                        <CheckCircle2 class="w-4 h-4 text-[#8F6F38] shrink-0" />
                                        <span>Cuci & Sanitasi Kabin</span>
                                    </div>
                                    <div class="flex items-center gap-2">
                                        <ShieldCheck class="w-4 h-4 text-[#8F6F38] shrink-0" />
                                        <span>Proteksi Asuransi All-Risk</span>
                                    </div>
                                </div>
                            </div>

                            <!-- Included Features & Touring Facilities -->
                            <div class="rounded-3xl bg-white p-6 sm:p-8 border border-[#EAE5DB] shadow-[0_4px_24px_rgba(20,20,19,0.04)] space-y-5">
                                <h3 class="font-serif text-base sm:text-lg font-bold text-[#141413] flex items-center gap-2">
                                    <Award class="w-5 h-5 text-[#B38E4F]" />
                                    <span>Fasilitas & Kelengkapan Sewa Gratis</span>
                                </h3>

                                <ul class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-xs sm:text-sm text-[#595752]">
                                    <li
                                        v-for="(feat, fIdx) in vehicle.features"
                                        :key="fIdx"
                                        class="flex items-center gap-2.5 rounded-xl bg-[#F7F5F0] p-3 border border-[#EAE5DB]"
                                    >
                                        <Check class="w-4 h-4 text-[#8F6F38] shrink-0" />
                                        <span>{{ feat }}</span>
                                    </li>
                                </ul>

                                <p v-if="vehicle.facilities" class="text-xs text-[#595752] bg-[#F7F5F0] p-4 rounded-xl leading-relaxed border border-[#EAE5DB]">
                                    <strong class="text-[#141413]">Paket Fasilitas Tambahan:</strong> {{ vehicle.facilities }}
                                </p>
                            </div>

                            <!-- Rental Terms & Requirements -->
                            <div class="rounded-3xl bg-white p-6 sm:p-8 border border-[#EAE5DB] shadow-[0_4px_24px_rgba(20,20,19,0.04)] space-y-5">
                                <div class="flex items-center gap-3">
                                    <div class="w-10 h-10 rounded-2xl bg-[#141413]/5 text-[#141413] flex items-center justify-center">
                                        <FileText class="w-5 h-5" />
                                    </div>
                                    <div>
                                        <h3 class="font-serif text-base sm:text-lg font-bold text-[#141413]">
                                            Ketentuan & Persyaratan Sewa
                                        </h3>
                                        <p class="font-mono text-xs text-[#73716B]">
                                            Verifikasi berkas 10-15 menit tanpa penahanan dokumen asli
                                        </p>
                                    </div>
                                </div>

                                <ul class="space-y-3 text-xs sm:text-sm text-[#595752]">
                                    <li
                                        v-for="(req, rIdx) in (vehicle.requirements || [
                                            'E-KTP Asli penyewa yang masih aktif',
                                            'SIM C / SIM A aktif yang sah dari Kepolisian',
                                            'Deposit jaminan Rp 50.000 untuk motor atau Rp 200.000 untuk mobil (Refundable 100% saat pengembalian)',
                                            'Toleransi keterlambatan hingga 60 menit secara cuma-cuma dengan konfirmasi terlebih dahulu'
                                        ])"
                                        :key="rIdx"
                                        class="flex items-start gap-3"
                                    >
                                        <CheckCircle2 class="w-4 h-4 text-[#8F6F38] shrink-0 mt-0.5" />
                                        <span>{{ req }}</span>
                                    </li>
                                </ul>
                            </div>
                        </div>

                        <!-- RIGHT COLUMN: Sticky Reactive Calculator & Online Booking Form -->
                        <div class="lg:col-span-5 sticky top-28 space-y-6">
                            
                            <!-- REACTIVE PRICE CALCULATOR CARD -->
                            <div class="rounded-3xl bg-white p-6 sm:p-8 border border-[#EAE5DB] shadow-[0_4px_24px_rgba(20,20,19,0.06)] space-y-6">
                                <div>
                                    <span class="font-mono text-xs uppercase tracking-wider text-[#B38E4F] font-semibold">
                                        Kalkulator Sewa Transparan
                                    </span>
                                    <h3 class="font-serif text-xl sm:text-2xl font-bold text-[#141413] mt-1">
                                        Estimasi Biaya Sewa
                                    </h3>
                                    <p class="text-xs text-[#73716B] mt-0.5">
                                        Perhitungan otomatis dan pas tanpa biaya tersembunyi
                                    </p>
                                </div>

                                <!-- Step 1: Duration Type Tabs -->
                                <div class="space-y-2">
                                    <label class="text-xs font-semibold text-[#141413] flex items-center justify-between">
                                        <span>1. Pilih Tipe Periode:</span>
                                        <span v-if="durationPeriod === 'weekly'" class="text-[#8F6F38] font-bold text-[11px]">Diskon ~10%</span>
                                        <span v-if="durationPeriod === 'monthly'" class="text-[#8F6F38] font-bold text-[11px]">Diskon ~25%</span>
                                    </label>

                                    <div class="grid grid-cols-3 gap-1.5 rounded-full bg-[#F3EFE7] p-1 font-mono text-xs font-semibold">
                                        <button
                                            type="button"
                                            @click="durationPeriod = 'daily'"
                                            class="rounded-full py-2.5 text-center transition-all cursor-pointer min-h-[44px] flex items-center justify-center"
                                            :class="[
                                                durationPeriod === 'daily'
                                                    ? 'bg-[#141413] text-[#FCFBF9] shadow-xs'
                                                    : 'text-[#595752] hover:text-[#141413]'
                                            ]"
                                        >
                                            Harian
                                        </button>
                                        <button
                                            type="button"
                                            @click="durationPeriod = 'weekly'"
                                            class="rounded-full py-2.5 text-center transition-all cursor-pointer min-h-[44px] flex items-center justify-center"
                                            :class="[
                                                durationPeriod === 'weekly'
                                                    ? 'bg-[#141413] text-[#FCFBF9] shadow-xs'
                                                    : 'text-[#595752] hover:text-[#141413]'
                                            ]"
                                        >
                                            Mingguan
                                        </button>
                                        <button
                                            type="button"
                                            @click="durationPeriod = 'monthly'"
                                            class="rounded-full py-2.5 text-center transition-all cursor-pointer min-h-[44px] flex items-center justify-center"
                                            :class="[
                                                durationPeriod === 'monthly'
                                                    ? 'bg-[#141413] text-[#FCFBF9] shadow-xs'
                                                    : 'text-[#595752] hover:text-[#141413]'
                                            ]"
                                        >
                                            Bulanan
                                        </button>
                                    </div>
                                </div>

                                <!-- Step 2: Duration Stepper -->
                                <div class="space-y-2">
                                    <label class="text-xs font-semibold text-[#141413] flex items-center justify-between">
                                        <span>2. Jumlah Durasi:</span>
                                        <span class="text-[#73716B] text-[11px]">Minimal 1 {{ durationPeriodLabel }}</span>
                                    </label>

                                    <div class="flex items-center gap-3">
                                        <button
                                            type="button"
                                            @click="decrementDuration"
                                            class="w-11 h-11 rounded-2xl bg-[#F7F5F0] text-[#141413] font-bold text-lg flex items-center justify-center hover:bg-[#EAE5DB] border border-[#EAE5DB] active:scale-95 transition cursor-pointer"
                                            aria-label="Kurangi durasi"
                                        >
                                            -
                                        </button>

                                        <div class="flex-1 flex items-center justify-center rounded-2xl bg-[#F7F5F0] border border-[#EAE5DB] py-2.5 px-4 font-serif text-base font-bold text-[#141413] min-h-[44px]">
                                            <span>{{ durationCount }} {{ durationPeriodLabel }}</span>
                                        </div>

                                        <button
                                            type="button"
                                            @click="incrementDuration"
                                            class="w-11 h-11 rounded-2xl bg-[#F7F5F0] text-[#141413] font-bold text-lg flex items-center justify-center hover:bg-[#EAE5DB] border border-[#EAE5DB] active:scale-95 transition cursor-pointer"
                                            aria-label="Tambah durasi"
                                        >
                                            +
                                        </button>
                                    </div>
                                </div>

                                <!-- Step 3: Pickup Method -->
                                <div class="space-y-2">
                                    <label class="text-xs font-semibold text-[#141413]">
                                        3. Metode Pengambilan & Serah Terima:
                                    </label>

                                    <div class="grid grid-cols-1 gap-2.5">
                                        <label
                                            class="flex items-start gap-3 p-3.5 rounded-2xl border transition-all cursor-pointer select-none"
                                            :class="[
                                                pickupMethod === 'garage'
                                                    ? 'bg-[#F7F5F0] border-[#B38E4F] ring-1 ring-[#B38E4F]'
                                                    : 'bg-white border-[#EAE5DB] hover:bg-[#F7F5F0]/60'
                                            ]"
                                        >
                                            <input
                                                type="radio"
                                                v-model="pickupMethod"
                                                value="garage"
                                                class="mt-1 text-[#141413] focus:ring-[#141413] cursor-pointer"
                                            />
                                            <div class="flex-1 text-xs">
                                                <div class="flex items-center justify-between">
                                                    <span class="font-bold text-[#141413]">Ambil Sendiri di Garasi Pusat</span>
                                                    <span class="font-bold text-[#8F6F38]">Gratis (Rp 0)</span>
                                                </div>
                                                <p class="text-[#73716B] text-[11px] mt-0.5">
                                                    Garasi Pusat Cilandak Jaksel, Hub Soetta, Gambir, atau BSD City
                                                </p>
                                            </div>
                                        </label>

                                        <label
                                            class="flex items-start gap-3 p-3.5 rounded-2xl border transition-all cursor-pointer select-none"
                                            :class="[
                                                pickupMethod === 'delivery'
                                                    ? 'bg-[#F7F5F0] border-[#B38E4F] ring-1 ring-[#B38E4F]'
                                                    : 'bg-white border-[#EAE5DB] hover:bg-[#F7F5F0]/60'
                                            ]"
                                        >
                                            <input
                                                type="radio"
                                                v-model="pickupMethod"
                                                value="delivery"
                                                class="mt-1 text-[#141413] focus:ring-[#141413] cursor-pointer"
                                            />
                                            <div class="flex-1 text-xs">
                                                <div class="flex items-center justify-between">
                                                    <span class="font-bold text-[#141413]">Layanan Antar Drop-Off ke Lokasi</span>
                                                    <span class="font-bold text-[#141413]">+Rp 25.000</span>
                                                </div>
                                                <p class="text-[#73716B] text-[11px] mt-0.5">
                                                    Diantar on-time ke Hotel, Stasiun, Rumah, atau Kantor Anda se-Jabodetabek
                                                </p>
                                            </div>
                                        </label>
                                    </div>
                                </div>

                                <!-- Step 4: Reactive Calculation Breakdown Matrix -->
                                <div class="rounded-2xl bg-[#F7F5F0] p-4 sm:p-5 space-y-3 border border-[#EAE5DB] text-xs">
                                    <div class="flex items-center justify-between text-[#595752]">
                                        <span>Tarif Sewa ({{ durationCount }} × {{ formatRupiah(unitPrice) }}):</span>
                                        <span class="font-mono font-semibold text-[#141413]">{{ formatRupiah(subtotalDurationPrice) }}</span>
                                    </div>
                                    <div class="flex items-center justify-between text-[#595752]">
                                        <span>Biaya Pengantaran:</span>
                                        <span class="font-mono font-semibold text-[#141413]">{{ formatRupiah(pickupFee) }}</span>
                                    </div>
                                    <div class="flex items-center justify-between text-[#595752]">
                                        <span>Proteksi Asuransi All-Risk:</span>
                                        <span class="font-semibold text-[#8F6F38]">Termasuk (Gratis)</span>
                                    </div>

                                    <div class="pt-3 border-t border-[#EAE5DB] flex items-baseline justify-between">
                                        <div>
                                            <span class="block font-serif text-xs font-bold text-[#141413]">Total Estimasi Biaya</span>
                                            <span class="text-[10px] text-[#73716B]">Tanpa biaya tersembunyi</span>
                                        </div>
                                        <span class="font-serif text-xl sm:text-2xl font-bold text-[#141413]">
                                            {{ formatRupiah(totalCalculatedPrice) }}
                                        </span>
                                    </div>
                                </div>

                                <!-- Step 5: Online Booking Form -->
                                <form @submit="handleOnlineBookingSubmit" class="space-y-3.5 pt-4 border-t border-[#EAE5DB]">
                                    <h4 class="font-serif text-sm font-bold text-[#141413]">
                                        Data Pemesan Kendaraan:
                                    </h4>

                                    <!-- Nama Lengkap -->
                                    <div>
                                        <label class="block font-mono text-[11px] font-semibold text-[#141413] mb-1">
                                            Nama Lengkap (sesuai KTP):
                                        </label>
                                        <input
                                            v-model="formFullName"
                                            type="text"
                                            required
                                            placeholder="Contoh: Budi Santoso"
                                            class="w-full rounded-xl bg-[#F7F5F0] px-3.5 py-3 text-xs text-[#141413] border border-[#EAE5DB] focus:border-[#141413] focus:bg-white focus:outline-none transition min-h-[44px]"
                                        />
                                    </div>

                                    <!-- Nomor WhatsApp -->
                                    <div>
                                        <label class="block font-mono text-[11px] font-semibold text-[#141413] mb-1">
                                            Nomor WhatsApp Aktif:
                                        </label>
                                        <input
                                            v-model="formWhatsapp"
                                            type="tel"
                                            required
                                            placeholder="Contoh: 081234567890"
                                            class="w-full rounded-xl bg-[#F7F5F0] px-3.5 py-3 text-xs text-[#141413] border border-[#EAE5DB] focus:border-[#141413] focus:bg-white focus:outline-none transition min-h-[44px]"
                                        />
                                    </div>

                                    <!-- Kategori & Tanggal -->
                                    <div class="grid grid-cols-2 gap-2.5">
                                        <div>
                                            <label class="block font-mono text-[11px] font-semibold text-[#141413] mb-1">
                                                Kategori Pelanggan:
                                            </label>
                                            <select
                                                v-model="formCategory"
                                                class="w-full rounded-xl bg-[#F7F5F0] px-3 py-2.5 text-xs text-[#141413] border border-[#EAE5DB] focus:border-[#141413] focus:outline-none transition cursor-pointer min-h-[44px]"
                                            >
                                                <option value="wisatawan">Wisatawan / Liburan</option>
                                                <option value="mahasiswa">Mahasiswa / Pelajar</option>
                                                <option value="pekerja">Pekerja / Dinas</option>
                                                <option value="umum">Pelanggan Umum</option>
                                            </select>
                                        </div>

                                        <div>
                                            <label class="block font-mono text-[11px] font-semibold text-[#141413] mb-1">
                                                Tanggal Mulai Sewa:
                                            </label>
                                            <input
                                                v-model="formStartDate"
                                                type="date"
                                                class="w-full rounded-xl bg-[#F7F5F0] px-3 py-2.5 text-xs text-[#141413] border border-[#EAE5DB] focus:border-[#141413] focus:outline-none transition min-h-[44px]"
                                            />
                                        </div>
                                    </div>

                                    <!-- Catatan / Alamat -->
                                    <div>
                                        <label class="block font-mono text-[11px] font-semibold text-[#141413] mb-1">
                                            Alamat Antar / Catatan Khusus:
                                        </label>
                                        <textarea
                                            v-model="formNotes"
                                            rows="2"
                                            placeholder="Tulis alamat drop-off hotel, stasiun, atau catatan spesifik..."
                                            class="w-full rounded-xl bg-[#F7F5F0] p-3 text-xs text-[#141413] border border-[#EAE5DB] focus:border-[#141413] focus:bg-white focus:outline-none transition"
                                        ></textarea>
                                    </div>

                                    <!-- Action Buttons -->
                                    <div class="pt-2 flex flex-col gap-2.5">
                                        <!-- WhatsApp Primary Action -->
                                        <a
                                            :href="getWhatsAppBookingUrl()"
                                            target="_blank"
                                            rel="noopener noreferrer"
                                            class="w-full py-3.5 px-5 rounded-full bg-[#141413] text-[#FCFBF9] text-xs sm:text-sm font-semibold text-center shadow-md hover:bg-[#2A2927] transition active:scale-[0.99] flex items-center justify-center gap-2 min-h-[44px]"
                                        >
                                            <Phone class="w-4 h-4 text-[#B38E4F]" />
                                            <span>Pesan Sekarang via WhatsApp</span>
                                        </a>

                                        <!-- Online Form Submit Button -->
                                        <button
                                            type="submit"
                                            :disabled="isSubmitting"
                                            class="w-full py-3 px-5 rounded-full bg-[#B38E4F] text-white text-xs sm:text-sm font-semibold text-center hover:bg-[#8F6F38] transition active:scale-[0.99] disabled:opacity-60 disabled:cursor-not-allowed flex items-center justify-center gap-2 min-h-[44px] cursor-pointer"
                                        >
                                            <span v-if="isSubmitting" class="w-4 h-4 border-2 border-white border-t-transparent rounded-full animate-spin"></span>
                                            <span>{{ isSubmitting ? 'Memproses Pesanan...' : 'Kirim Formulir Reservasi Online' }}</span>
                                        </button>
                                    </div>

                                    <div class="flex items-center justify-center gap-3 pt-1 text-[11px] text-[#73716B] text-center font-mono">
                                        <span class="flex items-center gap-1">
                                            <Clock class="w-3.5 h-3.5 text-[#8F6F38]" />
                                            Respon CS 15 Menit
                                        </span>
                                        <span>•</span>
                                        <span class="flex items-center gap-1">
                                            <ShieldCheck class="w-3.5 h-3.5 text-[#8F6F38]" />
                                            Proteksi All-Risk
                                        </span>
                                    </div>
                                </form>
                            </div>
                        </div>
                    </div>

                    <!-- RELATED FLEET SECTION -->
                    <div v-if="relatedVehicles.length > 0" class="mt-20 pt-12 border-t border-[#EAE5DB]">
                        <div class="flex items-center justify-between mb-8">
                            <div>
                                <span class="font-mono text-xs uppercase tracking-wider text-[#B38E4F] font-semibold">
                                    Pilihan Lainnya
                                </span>
                                <h3 class="font-serif text-2xl sm:text-3xl font-bold text-[#141413] mt-1">
                                    Rekomendasi Armada Serupa
                                </h3>
                            </div>
                            <Link href="/katalog" class="text-[#141413] hover:text-[#8F6F38] font-semibold text-xs sm:text-sm flex items-center gap-1.5 transition">
                                <span>Lihat Semua Unit</span>
                                <ArrowRight class="w-4 h-4" />
                            </Link>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
                            <VehicleCard
                                v-for="rel in relatedVehicles"
                                :key="rel.id"
                                :vehicle="rel"
                            />
                        </div>
                    </div>
                </div>
            </section>
        </div>

        <!-- SUCCESS RESERVATION MODAL -->
        <div
            v-if="showBookingSuccessModal"
            class="fixed inset-0 z-50 flex items-center justify-center p-4 bg-[#141413]/70 backdrop-blur-sm"
        >
            <div class="relative w-full max-w-md rounded-3xl bg-white p-6 sm:p-8 shadow-2xl border border-[#EAE5DB] text-center space-y-5">
                <div class="w-16 h-16 rounded-2xl bg-[#B38E4F]/10 text-[#8F6F38] flex items-center justify-center mx-auto">
                    <CheckCircle2 class="w-8 h-8" />
                </div>

                <h3 class="font-serif text-xl sm:text-2xl font-bold text-[#141413]">
                    Formulir Reservasi Diterima!
                </h3>

                <p class="text-xs sm:text-sm text-[#595752] leading-relaxed">
                    Terima kasih, <strong>{{ formFullName }}</strong>. Rincian sewa unit <strong>{{ vehicle.name }}</strong> (Total: <strong>{{ formatRupiah(totalCalculatedPrice) }}</strong>) telah dicatat oleh sistem kami.
                </p>

                <div class="rounded-2xl bg-[#F7F5F0] p-4 text-xs text-left text-[#595752] space-y-1.5 border border-[#EAE5DB]">
                    <p>• Unit: <strong class="text-[#141413]">{{ vehicle.name }}</strong></p>
                    <p>• Durasi: <strong class="text-[#141413]">{{ durationCount }} {{ durationPeriodLabel }}</strong></p>
                    <p>• Pengambilan: <strong class="text-[#141413]">{{ pickupMethod === 'delivery' ? 'Antar-Jemput (+Rp 25.000)' : 'Ambil di Garasi (Gratis)' }}</strong></p>
                </div>

                <div class="pt-2 flex flex-col gap-2.5">
                    <a
                        :href="getWhatsAppBookingUrl()"
                        target="_blank"
                        rel="noopener noreferrer"
                        class="w-full py-3.5 rounded-full bg-[#141413] text-[#FCFBF9] text-xs sm:text-sm font-semibold text-center hover:bg-[#2A2927] shadow-md transition flex items-center justify-center gap-2 min-h-[44px]"
                    >
                        <Phone class="w-4 h-4 text-[#B38E4F]" />
                        <span>Lanjutkan Konfirmasi ke WhatsApp</span>
                    </a>
                    <button
                        type="button"
                        @click="showBookingSuccessModal = false"
                        class="w-full py-2.5 rounded-full bg-[#F7F5F0] text-[#141413] text-xs font-semibold hover:bg-[#EAE5DB] transition min-h-[44px] cursor-pointer"
                    >
                        Tutup
                    </button>
                </div>
            </div>
        </div>
    </MainLayout>
</template>
