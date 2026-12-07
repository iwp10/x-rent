<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
import { Link, usePage } from '@inertiajs/vue3';

const page = usePage();

const isMobileMenuOpen = ref(false);
const isScrolled = ref(false);
const showWaTooltip = ref(true);

const toggleMobileMenu = () => {
    isMobileMenuOpen.value = !isMobileMenuOpen.value;
};

const closeMobileMenu = () => {
    isMobileMenuOpen.value = false;
};

const handleScroll = () => {
    isScrolled.value = window.scrollY > 20;
};

onMounted(() => {
    window.addEventListener('scroll', handleScroll);
});

onUnmounted(() => {
    window.removeEventListener('scroll', handleScroll);
});

const navLinks = [
    { label: 'Beranda', href: '/', isRoute: true },
    { label: 'Katalog', href: '/katalog', isRoute: true },
    { label: 'Armada Mobil', href: '/armada-mobil', isRoute: true },
    { label: 'Armada Motor', href: '/armada-motor', isRoute: true },
    { label: 'Cek Pesanan', href: '/cek-pesanan', isRoute: true },
    { label: 'Ketentuan', href: '/#syarat', isRoute: false },
    { label: 'Garasi', href: '/#lokasi', isRoute: false },
];

const isActive = (href) => {
    if (href === '/') return page.url === '/';
    return page.url.startsWith(href);
};

const waNumber = '6281288889999';
const waMessage = encodeURIComponent('Halo Concierge X-RENT, saya ingin reservasi unit kendaraan.');
const waUrl = `https://wa.me/${waNumber}?text=${waMessage}`;
</script>

<template>
    <div class="min-h-screen flex flex-col bg-[#F7F5F0] text-[#141413] antialiased selection:bg-[#B38E4F] selection:text-white">
        <!-- Floating Minimalist Glass Navbar (Inspired by Reference Image) -->
        <header
            class="fixed top-0 left-0 right-0 z-50 transition-all duration-300 px-4 sm:px-6 lg:px-8"
            :class="[isScrolled ? 'pt-3 sm:pt-4' : 'pt-4 sm:pt-6']"
        >
            <div class="max-w-[1360px] mx-auto">
                <div
                    class="rounded-full px-4 sm:px-6 py-2.5 sm:py-3 transition-all duration-300 flex items-center justify-between border"
                    :class="[
                        isScrolled
                            ? 'bg-white/90 backdrop-blur-xl border-white/70 shadow-[0_12px_32px_rgba(20,20,19,0.08)]'
                            : 'bg-white/80 backdrop-blur-lg border-white/50 shadow-[0_8px_24px_rgba(20,20,19,0.04)]'
                    ]"
                >
                    <!-- Brand Monogram & Wordmark -->
                    <Link href="/" class="flex items-center gap-3 group focus:outline-none focus-visible:ring-2 focus-visible:ring-[#B38E4F] rounded-full p-1">
                        <div class="w-9 h-9 sm:w-10 sm:h-10 rounded-full bg-[#141413] text-[#FAF8F5] flex items-center justify-center font-serif font-bold text-base sm:text-lg tracking-wider group-hover:bg-[#B38E4F] transition-colors duration-200 shadow-sm">
                            XR
                        </div>
                        <div class="flex flex-col">
                            <span class="font-serif text-lg sm:text-xl font-bold tracking-tight text-[#141413] leading-none">
                                X-RENT<span class="text-[#B38E4F]">.</span>
                            </span>
                            <span class="text-[9px] tracking-[0.2em] text-[#6E6A63] uppercase font-semibold mt-0.5">
                                Automotive
                            </span>
                        </div>
                    </Link>

                    <!-- Desktop Center Floating Pill Menu -->
                    <nav class="hidden lg:flex items-center gap-1 bg-[#EFECE4]/80 p-1.5 rounded-full border border-black/5 shadow-inner" aria-label="Main Navigation">
                        <template v-for="link in navLinks" :key="link.label">
                            <Link
                                v-if="link.isRoute"
                                :href="link.href"
                                class="px-4 py-1.5 rounded-full text-xs font-semibold transition-all duration-200 focus:outline-none focus-visible:ring-2 focus-visible:ring-[#B38E4F]"
                                :class="[
                                    isActive(link.href)
                                        ? 'bg-[#141413] text-white shadow-sm'
                                        : 'text-[#4A4742] hover:text-[#141413] hover:bg-white/70'
                                ]"
                            >
                                {{ link.label }}
                            </Link>
                            <a
                                v-else
                                :href="link.href"
                                class="px-4 py-1.5 rounded-full text-xs font-semibold text-[#4A4742] hover:text-[#141413] hover:bg-white/70 transition-all duration-200 focus:outline-none focus-visible:ring-2 focus-visible:ring-[#B38E4F]"
                            >
                                {{ link.label }}
                            </a>
                        </template>
                    </nav>

                    <!-- Right CTAs & Search Action -->
                    <div class="flex items-center gap-2.5 sm:gap-3">
                        <Link
                            href="/katalog"
                            class="w-9 h-9 sm:w-10 sm:h-10 rounded-full bg-white/90 hover:bg-white text-[#141413] border border-black/10 flex items-center justify-center transition shadow-xs focus:outline-none focus-visible:ring-2 focus-visible:ring-[#B38E4F]"
                            title="Cari Katalog Kendaraan"
                            aria-label="Cari Katalog Kendaraan"
                        >
                            <span class="material-symbols-outlined text-[18px]">search</span>
                        </Link>

                        <a
                            :href="waUrl"
                            target="_blank"
                            rel="noopener noreferrer"
                            class="inline-flex items-center gap-2 px-4 sm:px-5 py-2 sm:py-2.5 rounded-full bg-[#141413] text-white hover:bg-[#262523] text-xs font-bold tracking-wide transition shadow-sm active:scale-95 group focus:outline-none focus-visible:ring-2 focus-visible:ring-[#B38E4F]"
                        >
                            <span>Reservasi</span>
                            <span class="w-5 h-5 rounded-full bg-white/15 text-white flex items-center justify-center text-[13px] group-hover:translate-x-0.5 transition-transform">
                                →
                            </span>
                        </a>

                        <!-- Mobile Hamburger Button -->
                        <button
                            type="button"
                            @click="toggleMobileMenu"
                            class="lg:hidden w-10 h-10 rounded-full bg-white/90 border border-black/10 flex items-center justify-center text-[#141413] hover:bg-white transition focus:outline-none focus-visible:ring-2 focus-visible:ring-[#B38E4F]"
                            aria-label="Menu Navigasi"
                        >
                            <span class="material-symbols-outlined text-[22px]">
                                {{ isMobileMenuOpen ? 'close' : 'menu' }}
                            </span>
                        </button>
                    </div>
                </div>

                <!-- Mobile Drawer Menu -->
                <transition
                    enter-active-class="transition duration-200 ease-out"
                    enter-from-class="opacity-0 -translate-y-2 scale-98"
                    enter-to-class="opacity-100 translate-y-0 scale-100"
                    leave-active-class="transition duration-150 ease-in"
                    leave-from-class="opacity-100 translate-y-0 scale-100"
                    leave-to-class="opacity-0 -translate-y-2 scale-98"
                >
                    <div
                        v-if="isMobileMenuOpen"
                        class="lg:hidden mt-2 bg-white/95 backdrop-blur-xl border border-white/70 rounded-3xl p-5 shadow-2xl space-y-4"
                    >
                        <nav class="flex flex-col gap-1.5" aria-label="Mobile Navigation">
                            <template v-for="link in navLinks" :key="link.label">
                                <Link
                                    v-if="link.isRoute"
                                    :href="link.href"
                                    @click="closeMobileMenu"
                                    class="px-4 py-3 rounded-2xl text-sm font-semibold transition flex items-center justify-between"
                                    :class="[
                                        isActive(link.href)
                                            ? 'bg-[#141413] text-white font-bold'
                                            : 'text-[#141413] hover:bg-[#EFECE4]'
                                    ]"
                                >
                                    <span>{{ link.label }}</span>
                                    <span v-if="isActive(link.href)" class="w-1.5 h-1.5 rounded-full bg-[#B38E4F]"></span>
                                </Link>
                                <a
                                    v-else
                                    :href="link.href"
                                    @click="closeMobileMenu"
                                    class="px-4 py-3 rounded-2xl text-sm font-semibold text-[#141413] hover:bg-[#EFECE4] transition"
                                >
                                    {{ link.label }}
                                </a>
                            </template>
                        </nav>

                        <div class="pt-3 border-t border-[#EAE5DB] space-y-3">
                            <div class="p-3 bg-[#F7F5F0] rounded-2xl text-xs text-[#524E48] space-y-1">
                                <p class="font-bold text-[#141413] flex items-center gap-1.5">
                                    <span class="w-2 h-2 rounded-full bg-[#B38E4F]"></span>
                                    Garasi Cilandak & Hub Bandara Soetta
                                </p>
                                <p>Buka Setiap Hari (06.00 - 23.00 WIB) • Hotline: 0812-8888-9999</p>
                            </div>

                            <a
                                :href="waUrl"
                                target="_blank"
                                rel="noopener noreferrer"
                                @click="closeMobileMenu"
                                class="w-full flex items-center justify-center gap-2 px-5 py-3.5 rounded-full text-sm font-bold bg-[#141413] text-white hover:bg-black shadow-md transition"
                            >
                                <span class="material-symbols-outlined text-[18px]">chat</span>
                                <span>Hubungi Concierge WhatsApp</span>
                            </a>
                        </div>
                    </div>
                </transition>
            </div>
        </header>

        <!-- Main Content Area -->
        <main class="w-full flex-1 pt-24 sm:pt-28 lg:pt-28">
            <slot />
        </main>

        <!-- Floating WhatsApp Concierge Action Button -->
        <aside class="fixed bottom-6 right-6 z-50 flex items-center group pointer-events-none">
            <transition
                enter-active-class="transition duration-300 ease-out"
                enter-from-class="opacity-0 translate-y-2 scale-95"
                enter-to-class="opacity-100 translate-y-0 scale-100"
                leave-active-class="transition duration-200 ease-in"
                leave-from-class="opacity-100 translate-y-0 scale-100"
                leave-to-class="opacity-0 translate-y-2 scale-95"
            >
                <div
                    v-if="showWaTooltip"
                    class="pointer-events-auto mr-3 hidden sm:flex items-center gap-2.5 bg-white text-[#141413] shadow-[0_12px_28px_rgba(20,20,19,0.12)] px-4 py-2.5 rounded-full border border-black/5"
                >
                    <span class="w-2 h-2 rounded-full bg-[#B38E4F]"></span>
                    <span class="text-xs font-semibold">
                        Concierge WhatsApp 24 Jam
                    </span>
                    <button
                        type="button"
                        @click="showWaTooltip = false"
                        class="text-[#878278] hover:text-[#141413] ml-1 text-xs"
                        aria-label="Tutup pemberitahuan"
                    >
                        ✕
                    </button>
                </div>
            </transition>

            <a
                :href="waUrl"
                target="_blank"
                rel="noopener noreferrer"
                class="pointer-events-auto relative w-13 h-13 sm:w-14 sm:h-14 rounded-full bg-[#141413] text-white flex items-center justify-center shadow-[0_16px_32px_rgba(20,20,19,0.35)] hover:scale-105 active:scale-95 transition-transform duration-200 border border-white/20"
                aria-label="Hubungi Concierge X-RENT via WhatsApp"
            >
                <span class="material-symbols-outlined text-2xl text-[#EADEC9]">chat</span>
            </a>
        </aside>

        <!-- Editorial Automotive Footer -->
        <footer class="w-full bg-[#EFECE4] mt-20 border-t border-[#D9D2C3]/70 text-[#141413]">
            <div class="max-w-[1360px] mx-auto px-4 sm:px-6 lg:px-8 pt-16 pb-12">
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-12 gap-10">
                    <!-- Col 1: Brand Info -->
                    <div class="lg:col-span-5 space-y-4">
                        <div class="flex items-center gap-3">
                            <div class="w-9 h-9 rounded-full bg-[#141413] text-white flex items-center justify-center font-serif font-bold text-sm tracking-wider">
                                XR
                            </div>
                            <span class="font-serif text-2xl font-bold tracking-tight text-[#141413]">
                                X-RENT<span class="text-[#B38E4F]">.</span>
                            </span>
                        </div>
                        <p class="text-sm text-[#524E48] max-w-md leading-relaxed">
                            Layanan sewa kendaraan mobil dan motor dengan standar pemeliharaan presisi. Menghadirkan kenyamanan berkendara lepas kunci maupun bersama supir berpengalaman di seluruh area Jabodetabek.
                        </p>
                        <div class="space-y-1.5 text-xs text-[#6E6A63] pt-2">
                            <p class="font-semibold text-[#141413]">Badan Usaha Resmi:</p>
                            <p>PT X-RENT Mobilitas Indonesia</p>
                            <p>Hotline Layanan: (021) 7888-9999 / 0812-8888-9999</p>
                        </div>
                    </div>

                    <!-- Col 2: Jaringan Hub Garasi -->
                    <div class="lg:col-span-4 space-y-3">
                        <h3 class="font-serif text-base font-bold text-[#141413]">Jaringan Garasi & Hub</h3>
                        <div class="space-y-2.5 text-xs text-[#524E48]">
                            <div class="p-3 rounded-2xl bg-white/70 border border-white/80">
                                <p class="font-bold text-[#141413]">Garasi Pusat Cilandak:</p>
                                <p class="mt-0.5 leading-relaxed">Jl. Raya Otomotif No. 88, Cilandak Barat, Jakarta Selatan 12430</p>
                            </div>
                            <div class="p-3 rounded-2xl bg-white/70 border border-white/80">
                                <p class="font-bold text-[#141413]">Hub Bandara Soekarno-Hatta (T2 & T3):</p>
                                <p class="mt-0.5 leading-relaxed">Area Perimeter Selatan & Pool Shuttle Bandara</p>
                            </div>
                            <div class="p-3 rounded-2xl bg-white/70 border border-white/80">
                                <p class="font-bold text-[#141413]">Hub BSD City & Stasiun Gambir:</p>
                                <p class="mt-0.5 leading-relaxed">Ruko Golden Boulevard BSD & Pintu Utara Gambir</p>
                            </div>
                        </div>
                    </div>

                    <!-- Col 3: Navigasi Cepat -->
                    <div class="lg:col-span-3 space-y-3">
                        <h3 class="font-serif text-base font-bold text-[#141413]">Navigasi</h3>
                        <ul class="space-y-2 text-xs text-[#524E48]">
                            <li><Link class="hover:text-[#141413] transition-colors" href="/">Beranda</Link></li>
                            <li><Link class="hover:text-[#141413] transition-colors" href="/katalog">Katalog Lengkap Armada</Link></li>
                            <li><Link class="hover:text-[#141413] transition-colors" href="/armada-mobil">Pilihan Armada Mobil</Link></li>
                            <li><Link class="hover:text-[#141413] transition-colors" href="/armada-motor">Pilihan Armada Motor</Link></li>
                            <li><Link class="hover:text-[#141413] transition-colors" href="/cek-pesanan">Lacak Status Reservasi</Link></li>
                            <li><a class="hover:text-[#141413] transition-colors" href="/#syarat">Ketentuan & Syarat Sewa</a></li>
                            <li><a class="hover:text-[#141413] transition-colors" href="/#lokasi">Titik Pengambilan Garasi</a></li>
                            <li><a class="hover:text-[#141413] transition-colors" href="/#faq">Pusat Informasi & FAQ</a></li>
                        </ul>
                    </div>
                </div>

                <!-- Payment Methods Section -->
                <div class="mt-12 bg-white/80 rounded-3xl p-6 border border-white/90">
                    <div class="flex flex-col md:flex-row items-center justify-between gap-4">
                        <div class="flex flex-col text-center md:text-left">
                            <span class="text-xs uppercase text-[#6E6A63] font-bold tracking-wider">
                                Pembayaran Resmi
                            </span>
                            <span class="text-xs text-[#524E48] mt-0.5">
                                Virtual Account Bank, QRIS, Transfer Resmi, & Kartu Kredit
                            </span>
                        </div>
                        <div class="flex flex-wrap items-center justify-center gap-2 text-xs font-semibold text-[#141413]">
                            <span class="px-3 py-1.5 rounded-full bg-[#F7F5F0] border border-[#D9D2C3]">BCA</span>
                            <span class="px-3 py-1.5 rounded-full bg-[#F7F5F0] border border-[#D9D2C3]">Mandiri</span>
                            <span class="px-3 py-1.5 rounded-full bg-[#F7F5F0] border border-[#D9D2C3]">BRI</span>
                            <span class="px-3 py-1.5 rounded-full bg-[#F7F5F0] border border-[#D9D2C3]">BNI</span>
                            <span class="px-3 py-1.5 rounded-full bg-[#F7F5F0] border border-[#D9D2C3]">QRIS</span>
                            <span class="px-3 py-1.5 rounded-full bg-[#F7F5F0] border border-[#D9D2C3]">Visa / Mastercard</span>
                        </div>
                    </div>
                </div>

                <!-- Bottom Copyright -->
                <div class="mt-8 pt-6 border-t border-[#D9D2C3]/60 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-[#6E6A63]">
                    <p>© 2026 PT X-RENT Mobilitas Indonesia. Seluruh hak cipta dilindungi.</p>
                    <div class="flex items-center gap-5">
                        <a class="hover:text-[#141413] transition" href="/#syarat">Syarat Layanan</a>
                        <span>·</span>
                        <a class="hover:text-[#141413] transition" href="/#syarat">Kebijakan Privasi</a>
                        <span>·</span>
                        <a class="hover:text-[#141413] transition" :href="waUrl" target="_blank" rel="noopener noreferrer">Concierge WhatsApp</a>
                    </div>
                </div>
            </div>
        </footer>
    </div>
</template>
