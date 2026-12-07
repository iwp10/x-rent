<script setup>
import { ref, computed, watch } from 'vue';
import { Link } from '@inertiajs/vue3';

const props = defineProps({
    vehicle: {
        type: Object,
        required: true,
    },
    period: {
        type: String,
        default: 'daily',
    },
});

const priceMode = ref(props.period || 'daily');

watch(
    () => props.period,
    (newVal) => {
        if (newVal) {
            priceMode.value = newVal;
        }
    }
);

const currentPrice = computed(() => {
    if (!props.vehicle.prices) return 0;
    return props.vehicle.prices[priceMode.value] || props.vehicle.prices.daily || 0;
});

const durationSuffix = computed(() => {
    switch (priceMode.value) {
        case 'weekly':
            return '/ minggu';
        case 'monthly':
            return '/ bulan';
        default:
            return '/ hari';
    }
});

const discountBadge = computed(() => {
    if (priceMode.value === 'weekly') return 'Hemat ~10%';
    if (priceMode.value === 'monthly') return 'Hemat ~25%';
    return null;
});

const formatRupiah = (val) => {
    return new Intl.NumberFormat('id-ID', {
        style: 'currency',
        currency: 'IDR',
        maximumFractionDigits: 0,
    }).format(val);
};
</script>

<template>
    <div
        class="group flex flex-col overflow-hidden rounded-3xl bg-white shadow-[0_8px_24px_rgba(20,20,19,0.04)] hover:shadow-[0_20px_40px_rgba(20,20,19,0.08)] transition-all duration-300 hover:-translate-y-1 border border-[#EAE5DB]"
    >
        <!-- Vehicle Image & Atmospheric Overlays -->
        <div class="relative h-52 sm:h-56 w-full overflow-hidden bg-[#EFECE4]">
            <Link :href="`/armada/${vehicle.slug || vehicle.id}`" class="block h-full w-full">
                <img
                    :src="vehicle.image"
                    :alt="vehicle.name"
                    class="h-full w-full object-cover transition-transform duration-700 ease-out group-hover:scale-105"
                    loading="lazy"
                />
            </Link>

            <!-- Top Left Feature Badge -->
            <span
                v-if="vehicle.badge"
                class="absolute left-3.5 top-3.5 rounded-full bg-[#141413] text-[#FAF8F5] px-3 py-1 text-[11px] font-bold tracking-wider uppercase shadow-xs pointer-events-none"
            >
                {{ vehicle.badge }}
            </span>

            <!-- Top Right Status Badge -->
            <div
                class="absolute right-3.5 top-3.5 flex items-center gap-1.5 rounded-full px-3 py-1 backdrop-blur-md shadow-xs text-xs font-semibold pointer-events-none"
                :class="[
                    vehicle.status === 'available' || (vehicle.status === undefined && vehicle.is_available)
                        ? 'bg-white/90 text-[#141413] border border-black/10'
                        : vehicle.status === 'maintenance'
                        ? 'bg-white/90 text-[#BA1A1A] border border-[#BA1A1A]/20'
                        : 'bg-[#141413]/80 text-[#FAF8F5] border border-white/20'
                ]"
            >
                <span
                    class="h-2 w-2 rounded-full"
                    :class="[
                        vehicle.status === 'available' || (vehicle.status === undefined && vehicle.is_available)
                            ? 'bg-[#15803D]'
                            : vehicle.status === 'maintenance'
                            ? 'bg-[#BA1A1A]'
                            : 'bg-[#CA8A04]'
                    ]"
                ></span>
                <span class="text-[11px]">
                    {{ vehicle.status_label || (vehicle.is_available ? 'Tersedia' : 'Sedang Disewa') }}
                </span>
            </div>

            <!-- Bottom Left Specs Overlay Glass Pill -->
            <div class="absolute bottom-3 left-3.5 flex items-center gap-1.5 pointer-events-none">
                <span class="rounded-full bg-white/90 px-3 py-1 text-[11px] font-medium text-[#141413] backdrop-blur-md shadow-xs border border-white/60">
                    {{ vehicle.driver_option || 'Lepas Kunci' }}
                </span>
                <span
                    v-if="vehicle.transmission_label"
                    class="rounded-full bg-[#141413]/80 px-2.5 py-1 text-[10px] font-bold text-[#EADEC9] backdrop-blur-md shadow-xs uppercase tracking-wider"
                >
                    {{ vehicle.transmission_label }}
                </span>
            </div>
        </div>

        <!-- Card Body -->
        <div class="flex flex-1 flex-col p-6">
            <!-- Header Meta -->
            <div class="flex items-baseline justify-between text-xs">
                <span class="uppercase tracking-widest text-[#6E6A63] font-semibold">
                    {{ vehicle.category_label || vehicle.category }}
                </span>
                <span class="font-serif font-bold text-[#B38E4F]">
                    Tahun {{ vehicle.year }}
                </span>
            </div>

            <!-- Title -->
            <h3 class="mt-1.5 font-serif text-lg font-bold text-[#141413] group-hover:text-[#B38E4F] transition-colors leading-snug">
                <Link :href="`/armada/${vehicle.slug || vehicle.id}`" class="hover:underline focus:outline-none focus-visible:ring-2 focus-visible:ring-[#B38E4F] rounded-sm">
                    {{ vehicle.name }}
                </Link>
            </h3>

            <!-- Telemetry Spec Matrix -->
            <div class="mt-4 grid grid-cols-2 gap-2">
                <div
                    v-for="(spec, idx) in vehicle.specs"
                    :key="idx"
                    class="flex items-center gap-2 rounded-xl bg-[#F7F5F0] px-3 py-2 text-[#4A4742]"
                >
                    <span class="material-symbols-outlined text-[17px] text-[#B38E4F] shrink-0">
                        {{ spec.icon }}
                    </span>
                    <span class="text-xs truncate font-medium">{{ spec.label }}</span>
                </div>
            </div>

            <!-- Pricing Section & Interactive Tabs -->
            <div class="mt-5 pt-4 border-t border-[#EAE5DB] flex flex-col gap-3">
                <div class="flex items-center justify-between">
                    <span class="text-[11px] uppercase tracking-wider text-[#6E6A63] font-bold">
                        Pilihan Periode:
                    </span>
                    <span
                        v-if="discountBadge"
                        class="px-2.5 py-0.5 rounded-full text-[10px] font-bold bg-[#F6F1E8] text-[#8F6F38] uppercase tracking-wider border border-[#B38E4F]/20"
                    >
                        {{ discountBadge }}
                    </span>
                </div>

                <!-- Period Segment Switcher -->
                <div class="grid grid-cols-3 gap-1 rounded-full bg-[#EFECE4] p-1 text-xs font-semibold">
                    <button
                        type="button"
                        @click="priceMode = 'daily'"
                        class="rounded-full py-1.5 text-center transition-all focus:outline-none focus-visible:ring-2 focus-visible:ring-[#B38E4F]"
                        :class="[
                            priceMode === 'daily'
                                ? 'bg-[#141413] text-white shadow-xs'
                                : 'text-[#524E48] hover:text-[#141413]'
                        ]"
                    >
                        Harian
                    </button>
                    <button
                        type="button"
                        @click="priceMode = 'weekly'"
                        class="rounded-full py-1.5 text-center transition-all focus:outline-none focus-visible:ring-2 focus-visible:ring-[#B38E4F]"
                        :class="[
                            priceMode === 'weekly'
                                ? 'bg-[#141413] text-white shadow-xs'
                                : 'text-[#524E48] hover:text-[#141413]'
                        ]"
                    >
                        Mingguan
                    </button>
                    <button
                        type="button"
                        @click="priceMode = 'monthly'"
                        class="rounded-full py-1.5 text-center transition-all focus:outline-none focus-visible:ring-2 focus-visible:ring-[#B38E4F]"
                        :class="[
                            priceMode === 'monthly'
                                ? 'bg-[#141413] text-white shadow-xs'
                                : 'text-[#524E48] hover:text-[#141413]'
                        ]"
                    >
                        Bulanan
                    </button>
                </div>

                <!-- Price Display -->
                <div class="flex items-baseline justify-between mt-1">
                    <div>
                        <span class="text-[10px] uppercase tracking-wider text-[#6E6A63] font-bold block">Tarif Sewa</span>
                        <div class="flex items-baseline gap-1.5">
                            <span class="font-serif text-xl font-bold text-[#141413]">
                                {{ formatRupiah(currentPrice) }}
                            </span>
                            <span class="text-xs text-[#6E6A63] font-normal">
                                {{ durationSuffix }}
                            </span>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Action Buttons Grid -->
            <div class="mt-5 grid grid-cols-2 gap-2.5">
                <Link
                    :href="`/armada/${vehicle.slug || vehicle.id}`"
                    class="rounded-full bg-[#F7F5F0] hover:bg-[#EAE5DB] py-2.5 text-center text-xs font-bold text-[#141413] transition active:scale-95 flex items-center justify-center border border-[#EAE5DB] focus:outline-none focus-visible:ring-2 focus-visible:ring-[#B38E4F]"
                >
                    Detail Unit
                </Link>
                <Link
                    :href="`/armada/${vehicle.slug || vehicle.id}`"
                    class="flex items-center justify-center gap-1.5 rounded-full py-2.5 text-center text-xs font-bold text-white shadow-xs transition active:scale-95 focus:outline-none focus-visible:ring-2 focus-visible:ring-[#B38E4F]"
                    :class="[
                        vehicle.status === 'available' || (vehicle.status === undefined && vehicle.is_available)
                            ? 'bg-[#141413] hover:bg-black'
                            : 'bg-[#524E48] hover:bg-[#3E3C37]'
                    ]"
                >
                    <span class="material-symbols-outlined text-[15px]">
                        {{ (vehicle.status === 'available' || (vehicle.status === undefined && vehicle.is_available)) ? 'key' : 'event' }}
                    </span>
                    <span>{{ (vehicle.status === 'available' || (vehicle.status === undefined && vehicle.is_available)) ? 'Pesan Sewa' : 'Cek Jadwal' }}</span>
                </Link>
            </div>
        </div>
    </div>
</template>
