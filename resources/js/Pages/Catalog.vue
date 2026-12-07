<script setup>
import { ref, computed } from 'vue';
import { Head, Link } from '@inertiajs/vue3';
import MainLayout from '@/Layouts/MainLayout.vue';
import VehicleCard from '@/Components/VehicleCard.vue';

const props = defineProps({
    vehicles: {
        type: Array,
        default: () => [],
    },
    initialType: {
        type: String,
        default: 'all', // 'all' | 'motor' | 'mobil'
    },
    initialCategory: {
        type: String,
        default: 'all',
    },
    stats: {
        type: Object,
        default: () => ({
            total_units: '11+ Unit',
            service_guarantee: '100% Prima',
            insurance: 'All-Risk',
        }),
    },
    categories: {
        type: Array,
        default: () => [
            { id: 'all', label: 'Semua Kategori' },
            { id: 'matic-ekonomis', label: 'Matic Ekonomis (110-125cc)' },
            { id: 'matic-maxi', label: 'Maxi Scooter (150-160cc)' },
            { id: 'mobil-keluarga', label: 'MPV & Mobil Keluarga' },
            { id: 'hybrid-listrik', label: 'Hybrid & Elektrik' },
        ],
    },
});

// Reactive States for Catalog Filtering & Controls
const searchQuery = ref('');
const vehicleTypeFilter = ref(props.initialType || 'all'); // 'all' | 'motor' | 'mobil'
const categoryFilter = ref(props.initialCategory || 'all');
const transmissionFilter = ref('all'); // 'all' | 'matic' | 'manual'
const onlyAvailable = ref(false);
const sortBy = ref('popular'); // 'popular' | 'price-asc' | 'price-desc' | 'year'
const pricePeriod = ref('daily'); // 'daily' | 'weekly' | 'monthly'

// Modal Detail State
const selectedDetailVehicle = ref(null);
const selectedDetailPrice = ref(0);
const selectedDetailPeriod = ref('daily');

// Computed Filtered and Sorted Vehicles
const filteredVehicles = computed(() => {
    let list = [...props.vehicles];

    // 1. Filter by Vehicle Type (Motor vs Mobil vs Semua)
    if (vehicleTypeFilter.value !== 'all') {
        list = list.filter((v) => v.type === vehicleTypeFilter.value);
    }

    // 2. Filter by Sub-Category
    if (categoryFilter.value !== 'all') {
        list = list.filter((v) => (v.category?.slug || v.category) === categoryFilter.value);
    }

    // 3. Filter by Transmission (Matic vs Manual)
    if (transmissionFilter.value !== 'all') {
        list = list.filter((v) => {
            const trans = v.transmission?.toLowerCase() || '';
            if (transmissionFilter.value === 'matic') {
                return trans.includes('matic') || trans.includes('cvt') || trans.includes('otomatis');
            }
            if (transmissionFilter.value === 'manual') {
                return trans.includes('manual');
            }
            return true;
        });
    }

    // 4. Filter by availability (status === 'available')
    if (onlyAvailable.value) {
        list = list.filter((v) => v.status === 'available' || (v.status === undefined && v.is_available === true));
    }

    // 5. Filter by search query
    if (searchQuery.value.trim() !== '') {
        const query = searchQuery.value.toLowerCase().trim();
        list = list.filter((v) => {
            const nameMatch = v.name?.toLowerCase().includes(query);
            const brandMatch = v.brand?.toLowerCase().includes(query);
            const catMatch = v.category_label?.toLowerCase().includes(query);
            const subMatch = v.subtitle?.toLowerCase().includes(query);
            const transMatch = v.transmission_label?.toLowerCase().includes(query);
            return nameMatch || brandMatch || catMatch || subMatch || transMatch;
        });
    }

    // 6. Sort logic
    if (sortBy.value === 'price-asc') {
        list.sort((a, b) => {
            const priceA = a.prices?.[pricePeriod.value] || a.price_daily || 0;
            const priceB = b.prices?.[pricePeriod.value] || b.price_daily || 0;
            return priceA - priceB;
        });
    } else if (sortBy.value === 'price-desc') {
        list.sort((a, b) => {
            const priceA = a.prices?.[pricePeriod.value] || a.price_daily || 0;
            const priceB = b.prices?.[pricePeriod.value] || b.price_daily || 0;
            return priceB - priceA;
        });
    } else if (sortBy.value === 'year') {
        list.sort((a, b) => parseInt(b.year || 0) - parseInt(a.year || 0));
    }

    return list;
});

const isFilterActive = computed(() => {
    return (
        searchQuery.value.trim() !== '' ||
        vehicleTypeFilter.value !== 'all' ||
        categoryFilter.value !== 'all' ||
        transmissionFilter.value !== 'all' ||
        onlyAvailable.value === true ||
        sortBy.value !== 'popular' ||
        pricePeriod.value !== 'daily'
    );
});

const getVehicleTypeCount = (type) => {
    if (type === 'all') return props.vehicles.length;
    return props.vehicles.filter((v) => v.type === type).length;
};

const resetFilters = () => {
    searchQuery.value = '';
    vehicleTypeFilter.value = 'all';
    categoryFilter.value = 'all';
    transmissionFilter.value = 'all';
    onlyAvailable.value = false;
    sortBy.value = 'popular';
    pricePeriod.value = 'daily';
};

const openDetailModal = (vehicle, price, period) => {
    selectedDetailVehicle.value = vehicle;
    selectedDetailPrice.value = price;
    selectedDetailPeriod.value = period;
};

const closeDetailModal = () => {
    selectedDetailVehicle.value = null;
};

const formatRupiah = (val) => {
    return new Intl.NumberFormat('id-ID', {
        style: 'currency',
        currency: 'IDR',
        maximumFractionDigits: 0,
    }).format(val || 0);
};

const getPeriodSuffix = (period) => {
    switch (period) {
        case 'weekly':
            return '/ minggu';
        case 'monthly':
            return '/ bulan';
        default:
            return '/ hari';
    }
};

const getWhatsAppModalUrl = () => {
    if (!selectedDetailVehicle.value) return '#';
    const periodName = selectedDetailPeriod.value === 'weekly' ? 'Mingguan' : selectedDetailPeriod.value === 'monthly' ? 'Bulanan' : 'Harian';
    const priceFormatted = formatRupiah(selectedDetailPrice.value);
    const suffix = getPeriodSuffix(selectedDetailPeriod.value);
    const availabilityNote = selectedDetailVehicle.value.status === 'available' || selectedDetailVehicle.value.is_available ? 'Tersedia' : 'Cek Jadwal Berikutnya';

    const text = encodeURIComponent(
        `Halo Admin X-RENT, saya ingin sewa unit:\n*${selectedDetailVehicle.value.name}*\nPaket: *${periodName}* (${priceFormatted}${suffix})\nTransmisi: *${selectedDetailVehicle.value.transmission_label || 'Matic'}*\nStatus: *${availabilityNote}*\nOpsi: *${selectedDetailVehicle.value.driver_option || 'Lepas Kunci'}*\nMohon info ketersediaan dan verifikasi berkas.`
    );
    return `https://wa.me/6281288889999?text=${text}`;
};
</script>

<template>
    <Head title="Katalog Armada & Tarif Sewa - X-RENT Jakarta" />

    <MainLayout>
        <div class="flex flex-col w-full bg-[#F7F5F0]">
            <!-- EDITORIAL CATALOG HEADER -->
            <section class="w-full bg-[#EFECE4] border-b border-[#D9D2C3] pt-8 pb-12">
                <div class="max-w-[1360px] mx-auto px-4 sm:px-6 lg:px-8">
                    <!-- Breadcrumbs -->
                    <nav class="flex items-center gap-2 text-xs text-[#6E6A63] mb-4" aria-label="Breadcrumb">
                        <Link href="/" class="hover:text-[#141413] transition-colors flex items-center gap-1">
                            <span class="material-symbols-outlined text-[15px]">home</span>
                            <span>Beranda</span>
                        </Link>
                        <span>/</span>
                        <span class="text-[#141413] font-bold">Katalog Armada & Tarif</span>
                    </nav>

                    <div class="flex flex-col lg:flex-row lg:items-end lg:justify-between gap-6">
                        <div class="max-w-2xl">
                            <span class="text-xs uppercase tracking-widest text-[#B38E4F] font-bold block mb-2">
                                Katalog Resmi 2026
                            </span>
                            <h1 class="font-serif text-3xl sm:text-4xl lg:text-5xl font-bold text-[#141413] tracking-tight leading-tight">
                                Katalog Armada & Tarif Transparan
                            </h1>
                            <p class="mt-3 text-xs sm:text-sm text-[#524E48] leading-relaxed">
                                Pilihan motor matic lincah dan mobil keluarga terawat. Seluruh unit siap pakai dengan jaminan inspeksi 40 titik, asuransi All-Risk, dan verifikasi cepat melalui WhatsApp.
                            </p>
                        </div>

                        <!-- Trust Metric Pills -->
                        <div class="flex flex-wrap items-center gap-3">
                            <div class="flex items-center gap-3 rounded-full bg-white px-5 py-3 border border-[#EAE5DB] shadow-xs">
                                <span class="material-symbols-outlined text-[#B38E4F] text-[20px]">directions_car</span>
                                <div>
                                    <span class="block font-serif text-sm font-bold text-[#141413] leading-none">{{ vehicles.length }}+ Unit</span>
                                    <span class="text-[10px] text-[#6E6A63]">Armada Tersedia</span>
                                </div>
                            </div>
                            <div class="flex items-center gap-3 rounded-full bg-white px-5 py-3 border border-[#EAE5DB] shadow-xs">
                                <span class="material-symbols-outlined text-[#B38E4F] text-[20px]">verified_user</span>
                                <div>
                                    <span class="block font-serif text-sm font-bold text-[#141413] leading-none">All-Risk</span>
                                    <span class="text-[10px] text-[#6E6A63]">Proteksi Penuh</span>
                                </div>
                            </div>
                            <div class="flex items-center gap-3 rounded-full bg-white px-5 py-3 border border-[#EAE5DB] shadow-xs">
                                <span class="material-symbols-outlined text-[#B38E4F] text-[20px]">bolt</span>
                                <div>
                                    <span class="block font-serif text-sm font-bold text-[#141413] leading-none">15 Menit</span>
                                    <span class="text-[10px] text-[#6E6A63]">Verifikasi Cepat</span>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </section>

            <!-- STICKY CONTROL & FILTER TOOLBAR -->
            <section class="sticky top-16 sm:top-20 z-40 w-full bg-white/90 backdrop-blur-xl border-b border-[#EAE5DB] shadow-xs py-4 transition-all">
                <div class="max-w-[1360px] mx-auto px-4 sm:px-6 lg:px-8 space-y-4">
                    <!-- Row 1: Search Input + Type Pills -->
                    <div class="flex flex-col lg:flex-row items-stretch lg:items-center justify-between gap-4">
                        <!-- Search Bar -->
                        <div class="relative w-full lg:w-96">
                            <span class="material-symbols-outlined absolute left-4 top-1/2 -translate-y-1/2 text-[#878278] text-[18px] pointer-events-none">
                                search
                            </span>
                            <input
                                v-model="searchQuery"
                                type="text"
                                placeholder="Cari nama unit (Beat, NMAX, Avanza, Zenix)..."
                                class="w-full rounded-full bg-[#F7F5F0] pl-10 pr-10 py-2.5 text-xs text-[#141413] placeholder:text-[#878278] border border-[#EAE5DB] focus:bg-white focus:outline-none focus:ring-2 focus:ring-[#B38E4F] transition-all"
                            />
                            <button
                                v-if="searchQuery"
                                type="button"
                                @click="searchQuery = ''"
                                class="absolute right-3.5 top-1/2 -translate-y-1/2 text-[#878278] hover:text-[#141413] p-1"
                                title="Hapus pencarian"
                                aria-label="Hapus pencarian"
                            >
                                <span class="material-symbols-outlined text-[16px]">close</span>
                            </button>
                        </div>

                        <!-- Type Filters -->
                        <div class="flex items-center gap-2 overflow-x-auto pb-1 lg:pb-0 scrollbar-none">
                            <button
                                type="button"
                                @click="vehicleTypeFilter = 'all'"
                                class="shrink-0 rounded-full px-4 py-2 text-xs font-semibold transition-all flex items-center gap-1.5 focus:outline-none focus-visible:ring-2 focus-visible:ring-[#B38E4F]"
                                :class="[
                                    vehicleTypeFilter === 'all'
                                        ? 'bg-[#141413] text-white shadow-xs font-bold'
                                        : 'bg-[#F7F5F0] text-[#524E48] hover:text-[#141413] border border-[#EAE5DB]'
                                ]"
                            >
                                <span class="material-symbols-outlined text-[16px]">apps</span>
                                <span>Semua Unit</span>
                                <span class="rounded-full px-1.5 text-[10px]" :class="vehicleTypeFilter === 'all' ? 'bg-white/20 text-white' : 'bg-[#EAE5DB]'">
                                    {{ getVehicleTypeCount('all') }}
                                </span>
                            </button>

                            <button
                                type="button"
                                @click="vehicleTypeFilter = 'motor'"
                                class="shrink-0 rounded-full px-4 py-2 text-xs font-semibold transition-all flex items-center gap-1.5 focus:outline-none focus-visible:ring-2 focus-visible:ring-[#B38E4F]"
                                :class="[
                                    vehicleTypeFilter === 'motor'
                                        ? 'bg-[#141413] text-white shadow-xs font-bold'
                                        : 'bg-[#F7F5F0] text-[#524E48] hover:text-[#141413] border border-[#EAE5DB]'
                                ]"
                            >
                                <span class="material-symbols-outlined text-[16px]">two_wheeler</span>
                                <span>Motor</span>
                                <span class="rounded-full px-1.5 text-[10px]" :class="vehicleTypeFilter === 'motor' ? 'bg-white/20 text-white' : 'bg-[#EAE5DB]'">
                                    {{ getVehicleTypeCount('motor') }}
                                </span>
                            </button>

                            <button
                                type="button"
                                @click="vehicleTypeFilter = 'mobil'"
                                class="shrink-0 rounded-full px-4 py-2 text-xs font-semibold transition-all flex items-center gap-1.5 focus:outline-none focus-visible:ring-2 focus-visible:ring-[#B38E4F]"
                                :class="[
                                    vehicleTypeFilter === 'mobil'
                                        ? 'bg-[#141413] text-white shadow-xs font-bold'
                                        : 'bg-[#F7F5F0] text-[#524E48] hover:text-[#141413] border border-[#EAE5DB]'
                                ]"
                            >
                                <span class="material-symbols-outlined text-[16px]">directions_car</span>
                                <span>Mobil</span>
                                <span class="rounded-full px-1.5 text-[10px]" :class="vehicleTypeFilter === 'mobil' ? 'bg-white/20 text-white' : 'bg-[#EAE5DB]'">
                                    {{ getVehicleTypeCount('mobil') }}
                                </span>
                            </button>
                        </div>
                    </div>

                    <!-- Row 2: Transmisi, Period, Only Available, Sort -->
                    <div class="flex flex-wrap items-center justify-between gap-3 pt-3 border-t border-[#EAE5DB] text-xs">
                        <div class="flex flex-wrap items-center gap-3">
                            <!-- Transmisi Selector -->
                            <div class="flex items-center gap-1.5 bg-[#F7F5F0] px-3 py-1.5 rounded-full border border-[#EAE5DB]">
                                <span class="text-[#6E6A63] font-medium">Transmisi:</span>
                                <select
                                    v-model="transmissionFilter"
                                    class="bg-transparent text-xs text-[#141413] font-bold focus:outline-none cursor-pointer"
                                >
                                    <option value="all">Semua Transmisi</option>
                                    <option value="matic">Matic / CVT</option>
                                    <option value="manual">Manual</option>
                                </select>
                            </div>

                            <!-- Pricing Period Switcher -->
                            <div class="flex items-center gap-1 bg-[#EFECE4] p-1 rounded-full text-xs font-semibold">
                                <button
                                    type="button"
                                    @click="pricePeriod = 'daily'"
                                    class="rounded-full px-3 py-1 transition-all"
                                    :class="[
                                        pricePeriod === 'daily'
                                            ? 'bg-[#141413] text-white font-bold shadow-xs'
                                            : 'text-[#524E48] hover:text-[#141413]'
                                    ]"
                                >
                                    Harian
                                </button>
                                <button
                                    type="button"
                                    @click="pricePeriod = 'weekly'"
                                    class="rounded-full px-3 py-1 transition-all flex items-center gap-1"
                                    :class="[
                                        pricePeriod === 'weekly'
                                            ? 'bg-[#141413] text-white font-bold shadow-xs'
                                            : 'text-[#524E48] hover:text-[#141413]'
                                    ]"
                                >
                                    <span>Mingguan</span>
                                    <span class="rounded-full bg-[#F6F1E8] text-[#8F6F38] text-[9px] font-bold px-1.5">Hemat 10%</span>
                                </button>
                                <button
                                    type="button"
                                    @click="pricePeriod = 'monthly'"
                                    class="rounded-full px-3 py-1 transition-all flex items-center gap-1"
                                    :class="[
                                        pricePeriod === 'monthly'
                                            ? 'bg-[#141413] text-white font-bold shadow-xs'
                                            : 'text-[#524E48] hover:text-[#141413]'
                                    ]"
                                >
                                    <span>Bulanan</span>
                                    <span class="rounded-full bg-[#F6F1E8] text-[#8F6F38] text-[9px] font-bold px-1.5">Hemat 25%</span>
                                </button>
                            </div>

                            <!-- Availability Toggle -->
                            <label class="flex items-center gap-2 cursor-pointer select-none py-1 px-3 rounded-full hover:bg-[#EFECE4] transition">
                                <input
                                    v-model="onlyAvailable"
                                    type="checkbox"
                                    class="w-4 h-4 rounded text-[#141413] focus:ring-0 cursor-pointer"
                                />
                                <span class="text-[#141413] font-semibold flex items-center gap-1.5">
                                    <span class="w-2 h-2 rounded-full bg-[#15803D]"></span>
                                    Hanya Unit Tersedia
                                </span>
                            </label>
                        </div>

                        <!-- Sort & Reset -->
                        <div class="flex items-center gap-3 ml-auto">
                            <div class="flex items-center gap-1.5">
                                <span class="text-[#6E6A63] font-medium hidden md:inline">Urutkan:</span>
                                <select
                                    v-model="sortBy"
                                    class="rounded-full bg-[#F7F5F0] border border-[#EAE5DB] px-3.5 py-1.5 text-xs text-[#141413] font-semibold focus:outline-none transition cursor-pointer"
                                >
                                    <option value="popular">Paling Populer</option>
                                    <option value="price-asc">Tarif: Termurah ke Tertinggi</option>
                                    <option value="price-desc">Tarif: Tertinggi ke Termurah</option>
                                    <option value="year">Tahun: Terbaru</option>
                                </select>
                            </div>

                            <button
                                v-if="isFilterActive"
                                type="button"
                                @click="resetFilters"
                                class="inline-flex items-center gap-1 px-3 py-1.5 rounded-full bg-[#EFECE4] text-[#141413] hover:bg-[#D9D2C3] transition text-xs font-semibold"
                                title="Reset filter"
                            >
                                <span class="material-symbols-outlined text-[15px]">restart_alt</span>
                                <span>Reset</span>
                            </button>
                        </div>
                    </div>
                </div>
            </section>

            <!-- CATALOG VEHICLE GRID -->
            <section class="w-full py-12 lg:py-16">
                <div class="max-w-[1360px] mx-auto px-4 sm:px-6 lg:px-8">
                    <!-- Results Count Bar -->
                    <div class="flex items-center justify-between mb-8 pb-3 border-b border-[#EAE5DB]">
                        <div class="flex items-center gap-2">
                            <span class="text-xs sm:text-sm font-bold text-[#141413]">
                                Menampilkan
                                <span class="text-[#B38E4F]">{{ filteredVehicles.length }}</span>
                                dari {{ vehicles.length }} unit armada
                            </span>
                        </div>

                        <span class="text-xs text-[#6E6A63]">
                            Tarif Tampil: <strong class="text-[#141413] capitalize">{{ pricePeriod === 'weekly' ? 'Mingguan' : pricePeriod === 'monthly' ? 'Bulanan' : 'Harian' }}</strong>
                        </span>
                    </div>

                    <!-- Vehicle Cards Grid -->
                    <div
                        v-if="filteredVehicles.length > 0"
                        class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6"
                    >
                        <VehicleCard
                            v-for="vehicle in filteredVehicles"
                            :key="vehicle.id"
                            :vehicle="vehicle"
                            :period="pricePeriod"
                            @open-detail="openDetailModal"
                        />
                    </div>

                    <!-- Empty State (R-27 compliant) -->
                    <div
                        v-else
                        class="rounded-3xl bg-white p-12 text-center max-w-lg mx-auto border border-[#EAE5DB] shadow-xs"
                    >
                        <div class="w-16 h-16 rounded-full bg-[#F7F5F0] text-[#878278] flex items-center justify-center mx-auto mb-4 border border-[#EAE5DB]">
                            <span class="material-symbols-outlined text-[32px]">search_off</span>
                        </div>
                        <h3 class="font-serif text-lg font-bold text-[#141413]">
                            Tidak Ada Armada yang Sesuai
                        </h3>
                        <p class="text-xs text-[#524E48] mt-2 leading-relaxed">
                            Kami tidak menemukan unit yang cocok dengan kriteria filter saat ini{{ searchQuery ? ` untuk kata kunci "${searchQuery}"` : '' }}. Coba ganti opsi transmisi atau nonaktifkan pilihan "Hanya Unit Tersedia".
                        </p>
                        <div class="mt-6 flex justify-center">
                            <button
                                type="button"
                                @click="resetFilters"
                                class="inline-flex items-center gap-2 rounded-full bg-[#141413] text-white px-6 py-2.5 text-xs font-bold hover:bg-black transition shadow-xs"
                            >
                                <span class="material-symbols-outlined text-[16px]">refresh</span>
                                <span>Reset Semua Filter</span>
                            </button>
                        </div>
                    </div>

                    <!-- Corporate & Custom Callout Banner -->
                    <div class="mt-16 rounded-3xl bg-[#141413] text-white p-8 sm:p-10 border border-white/10 shadow-xl flex flex-col lg:flex-row items-start lg:items-center justify-between gap-6">
                        <div class="space-y-2 max-w-2xl">
                            <span class="px-3 py-1 rounded-full bg-white/10 text-[#DFC8A5] text-[11px] font-bold tracking-wider uppercase border border-white/15">
                                Rental Perusahaan & Wisata
                            </span>
                            <h3 class="font-serif text-xl sm:text-2xl font-bold text-[#FAF8F5]">
                                Butuh Kontrak Bulanan atau Armada Wisata Rombongan?
                            </h3>
                            <p class="text-xs sm:text-sm text-[#D9D2C3] leading-relaxed">
                                Dapatkan penawaran tarif korporat khusus dengan fasilitas unit pengganti cepat, faktur pajak resmi, dan pilihan unit seragam siap pakai.
                            </p>
                        </div>

                        <a
                            href="https://wa.me/6281288889999?text=Halo%20X-RENT,%20saya%20ingin%20konsultasi%20rental%20kendaraan%20kontrak%20bulanan/rombongan"
                            target="_blank"
                            rel="noopener noreferrer"
                            class="px-6 py-3.5 rounded-full bg-[#FAF8F5] text-[#141413] hover:bg-white text-xs font-bold tracking-wide transition shadow-sm shrink-0 active:scale-95"
                        >
                            Konsultasi via WhatsApp
                        </a>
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
                    aria-label="Tutup Detail"
                >
                    ✕
                </button>

                <div class="relative h-52 rounded-2xl overflow-hidden bg-[#EFECE4] mb-5">
                    <img
                        :src="selectedDetailVehicle.image"
                        :alt="selectedDetailVehicle.name"
                        class="w-full h-full object-cover"
                    />
                    <span class="absolute top-3 left-3 rounded-full bg-[#141413] px-3 py-1 text-[11px] text-white font-bold tracking-wider uppercase">
                        {{ selectedDetailVehicle.category_label || selectedDetailVehicle.category }}
                    </span>
                </div>

                <div class="flex items-start justify-between gap-4">
                    <div>
                        <h3 class="font-serif text-xl font-bold text-[#141413]">
                            {{ selectedDetailVehicle.name }}
                        </h3>
                        <p class="text-xs text-[#6E6A63] mt-0.5">
                            Tahun {{ selectedDetailVehicle.year }} · Transmisi: {{ selectedDetailVehicle.transmission_label || 'Matic' }} · Opsi: {{ selectedDetailVehicle.driver_option }}
                        </p>
                    </div>

                    <div class="text-right shrink-0">
                        <span class="text-[10px] text-[#6E6A63] uppercase block font-bold">
                            Tarif {{ selectedDetailPeriod === 'weekly' ? 'Mingguan' : selectedDetailPeriod === 'monthly' ? 'Bulanan' : 'Harian' }}
                        </span>
                        <div class="font-serif text-lg font-bold text-[#141413]">
                            {{ formatRupiah(selectedDetailPrice) }}
                            <span class="text-xs font-normal text-[#6E6A63]">{{ getPeriodSuffix(selectedDetailPeriod) }}</span>
                        </div>
                    </div>
                </div>

                <p v-if="selectedDetailVehicle.subtitle" class="mt-3 text-xs bg-[#F7F5F0] p-3 rounded-2xl text-[#141413] font-medium leading-relaxed">
                    {{ selectedDetailVehicle.subtitle }}
                </p>

                <!-- Spec Grid -->
                <div class="mt-4 pt-3 border-t border-[#EAE5DB]">
                    <p class="text-xs font-bold text-[#141413] mb-2">Spesifikasi Unit:</p>
                    <div class="grid grid-cols-2 gap-2">
                        <div
                            v-for="(spec, sIdx) in selectedDetailVehicle.specs"
                            :key="sIdx"
                            class="flex items-center gap-2 rounded-xl bg-[#F7F5F0] px-3 py-2 text-xs text-[#141413]"
                        >
                            <span class="material-symbols-outlined text-[17px] text-[#B38E4F] shrink-0">
                                {{ spec.icon }}
                            </span>
                            <span class="truncate font-medium">{{ spec.label }}</span>
                        </div>
                    </div>
                </div>

                <!-- Features List -->
                <div v-if="selectedDetailVehicle.features" class="mt-4 pt-3 border-t border-[#EAE5DB]">
                    <p class="text-xs font-bold text-[#141413] mb-2">Fasilitas Termasuk:</p>
                    <ul class="grid grid-cols-2 gap-2 text-xs text-[#524E48]">
                        <li
                            v-for="(feat, fIdx) in selectedDetailVehicle.features"
                            :key="fIdx"
                            class="flex items-center gap-1.5"
                        >
                            <span class="material-symbols-outlined text-[16px] text-[#B38E4F] shrink-0">check</span>
                            <span class="truncate">{{ feat }}</span>
                        </li>
                    </ul>
                </div>

                <!-- Action CTAs -->
                <div class="mt-6 flex items-center gap-3 pt-3 border-t border-[#EAE5DB]">
                    <button
                        type="button"
                        @click="closeDetailModal"
                        class="flex-1 py-3 rounded-full bg-[#F7F5F0] text-xs font-bold text-[#141413] hover:bg-[#EAE5DB] transition"
                    >
                        Tutup
                    </button>
                    <a
                        :href="getWhatsAppModalUrl()"
                        target="_blank"
                        rel="noopener noreferrer"
                        class="flex-1 py-3 rounded-full bg-[#141413] text-xs font-bold text-white text-center hover:bg-black shadow-sm transition active:scale-95 flex items-center justify-center gap-1.5"
                    >
                        <span class="material-symbols-outlined text-[16px]">chat</span>
                        <span>Sewa via WhatsApp</span>
                    </a>
                </div>
            </div>
        </div>
    </MainLayout>
</template>
