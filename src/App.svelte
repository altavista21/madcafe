<script>
  import { onMount } from 'svelte';
  let activeFilter = $state('Semua');
  let menuOpen = $state(false);
  let cart = $state({});
  let ticket = $state(null);
  let nextQueueNumber = 1;
  const queueStorageKey = 'madcafe_queue_state';

  onMount(() => {
    try {
      const saved = JSON.parse(localStorage.getItem(queueStorageKey) || '{}');
      if (Number.isInteger(saved.nextQueueNumber) && saved.nextQueueNumber > 0) nextQueueNumber = saved.nextQueueNumber;
      if (saved.ticket && typeof saved.ticket.number === 'string' && Array.isArray(saved.ticket.items) && Number.isFinite(saved.ticket.total)) ticket = saved.ticket;
    } catch {
      localStorage.removeItem(queueStorageKey);
    }
  });

  const filters = ['Semua', 'Roti', 'Kue', 'Kopi', 'Teh'];
  const menuItems = [
    { name: 'Butter Croissant', category: 'Roti', description: 'Pastry renyah dengan lapisan buttery.', price: 'Rp10.000', amount: 10000, image: 'photo-1555507036-ab1f4038808a', alt: 'Croissant butter' },
    { name: 'Fresh Daily Bread', category: 'Roti', description: 'Roti lembut untuk teman santai.', price: 'Rp12.000', amount: 12000, image: 'photo-1509440159596-0249088772ff', alt: 'Roti artisan' },
    { name: 'Chocolate Cake', category: 'Kue', description: 'Kue cokelat dengan rasa rich.', price: 'Rp28.000', amount: 28000, image: 'photo-1578985545062-69928b1d9587', alt: 'Chocolate cake' },
    { name: 'Sweet Treat', category: 'Kue', description: 'Manis lembut untuk mood yang baik.', price: 'Rp25.000', amount: 25000, image: 'photo-1488477181946-6428a0291777', alt: 'Dessert cake' },
    { name: 'Cafe Latte', category: 'Kopi', description: 'Espresso dan susu creamy, hot / iced.', price: 'Rp25.000', amount: 25000, image: 'photo-1509042239860-f550ce710b93', alt: 'Kopi latte' },
    { name: 'Iced Coffee', category: 'Kopi', description: 'Kopi dingin untuk recharge harimu.', price: 'Rp22.000', amount: 22000, image: 'photo-1461023058943-07fcbe16d735', alt: 'Iced coffee' },
    { name: 'Classic Tea', category: 'Teh', description: 'Teh pilihan, disajikan panas / dingin.', price: 'Rp15.000', amount: 15000, image: 'photo-1795782385215-fe356be906ac', alt: 'Teh hangat' },
    { name: 'Fresh Iced Tea', category: 'Teh', description: 'Segar dan ringan, cocok kapan saja.', price: 'Rp18.000', amount: 18000, image: 'photo-1556679343-c7306c1976bc', alt: 'Iced tea segar' }
  ];
  const visibleItems = $derived(activeFilter === 'Semua' ? menuItems : menuItems.filter(item => item.category === activeFilter));
  const cartItems = $derived(menuItems.filter(item => (cart[item.name] ?? 0) > 0).map(item => ({ ...item, quantity: cart[item.name] })));
  const cartTotal = $derived(cartItems.reduce((sum, item) => sum + item.amount * item.quantity, 0));
  const cartCount = $derived(cartItems.reduce((sum, item) => sum + item.quantity, 0));
  const rupiah = amount => new Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR', maximumFractionDigits: 0 }).format(amount);
  const addToCart = name => { cart = { ...cart, [name]: (cart[name] ?? 0) + 1 }; ticket = null; };
  const removeFromCart = name => {
    const updated = { ...cart };
    if ((updated[name] ?? 0) <= 1) delete updated[name];
    else updated[name] -= 1;
    cart = updated;
    ticket = null;
  };
  const orderAtCashier = () => {
    if (cartCount === 0) return;
    ticket = {
      number: `A${String(nextQueueNumber).padStart(3, '0')}`,
      items: cartItems.map(item => ({ name: item.name, quantity: item.quantity, amount: item.amount })),
      total: cartTotal
    };
    nextQueueNumber += 1;
    try {
      localStorage.setItem(queueStorageKey, JSON.stringify({ nextQueueNumber, ticket }));
    } catch {
      // Queue still works for this session if browser storage is unavailable.
    }
    cart = {};
  };
  const photo = (id, width = 800) => `https://images.unsplash.com/${id}?auto=format&fit=crop&w=${width}&q=85`;
  const directions = 'https://www.google.com/maps/search/?api=1&query=Jl.+Jend.+Sudirman+No.+40+SCBD+Jakarta+Selatan';
  const mapEmbed = 'https://www.google.com/maps?q=Jl.%20Jend.%20Sudirman%20No.%2040%2C%20SCBD%2C%20Jakarta%20Selatan&output=embed';
</script>

<svelte:head>
  <title>MadCafe — Fresh Bakes, Good Days</title>
  <meta name="description" content="Roti fresh, kue, kopi, dan teh di SCBD, Jakarta Selatan. Dine in atau takeaway." />
</svelte:head>

<div class="bg-cafe px-4 py-2 text-center text-[10px] tracking-[.18em] text-[#fff4d6] sm:text-xs">A LITTLE WARMTH IN EVERY BITE · SCBD, JAKARTA</div>
<header class="sticky top-0 z-30 border-b border-[#e9dcc0]/80 bg-[#fffdf6]/95 backdrop-blur">
  <div class="mx-auto flex h-[68px] max-w-6xl items-center justify-between gap-5 px-4 sm:h-[76px] sm:px-6">
    <a href="#home" class="font-display text-[27px] font-extrabold tracking-[-1.5px] sm:text-[29px]" aria-label="MadCafe beranda">Mad<span class="text-[#a87537]">Cafe</span>.</a>
    <button class="inline-flex min-h-11 min-w-11 items-center justify-center rounded-full text-2xl md:hidden" aria-label={menuOpen ? 'Tutup navigasi' : 'Buka navigasi'} aria-expanded={menuOpen} onclick={() => menuOpen = !menuOpen}>{menuOpen ? '×' : '☰'}</button>
    <nav class={menuOpen ? 'absolute left-0 right-0 top-[68px] flex flex-col gap-2 border-b border-[#e9dcc0] bg-[#fffdf6] px-6 py-4 md:static md:flex md:flex-row md:items-center md:gap-7 md:border-0 md:bg-transparent md:p-0' : 'hidden md:flex md:items-center md:gap-7'} aria-label="Navigasi utama">
      <a onclick={() => menuOpen = false} href="#menu" class="flex min-h-11 items-center text-sm font-semibold text-cafe-soft hover:text-[#a87537]">Menu</a>
      <a onclick={() => menuOpen = false} href="#story" class="flex min-h-11 items-center text-sm font-semibold text-cafe-soft hover:text-[#a87537]">Cerita Kami</a>
      <a onclick={() => menuOpen = false} href="#order" class="flex min-h-11 items-center text-sm font-semibold text-cafe-soft hover:text-[#a87537]">Cara Pesan</a>
      <a onclick={() => menuOpen = false} href="#visit" class="flex min-h-11 items-center text-sm font-semibold text-cafe-soft hover:text-[#a87537]">Lokasi</a>
    </nav>
    <a href="#menu" class="hidden min-h-11 items-center rounded-full bg-cafe px-5 text-xs font-bold text-[#fff9e8] transition hover:-translate-y-0.5 hover:bg-cafe-soft md:inline-flex">Jelajahi Menu ↗</a>
  </div>
</header>

<main>
  <section id="home" class="overflow-hidden bg-butter-light">
    <div class="mx-auto grid max-w-6xl items-center gap-10 px-4 py-14 sm:px-6 sm:py-20 lg:grid-cols-2 lg:gap-14">
      <div>
        <p class="text-[11px] font-bold uppercase tracking-[.2em] text-[#98703c]">Bakery · Coffee · Tea</p>
        <h1 class="mt-4 font-display text-[54px] font-bold leading-[1.02] tracking-[-2.8px] sm:text-7xl">Fresh bakes.<br /><span class="text-[#a87537]">Good days.</span></h1>
        <p class="mt-5 max-w-md text-sm leading-7 text-[#715b45] sm:text-base">Tempat singgah untuk roti hangat, kue yang bikin senyum, dan kopi favoritmu. Dibuat untuk menemani jeda kecil di tengah hari.</p>
        <div class="mt-7 flex flex-wrap gap-3">
          <a href="#menu" class="inline-flex min-h-12 items-center rounded-full bg-cafe px-6 text-sm font-bold text-[#fff9e8] transition hover:-translate-y-0.5 hover:bg-cafe-soft">Lihat Menu</a>
          <a href="#visit" class="inline-flex min-h-12 items-center rounded-full border border-[#cdb98d] px-6 text-sm font-bold text-cafe hover:bg-white/60">Temukan Kami</a>
        </div>
        <div class="mt-7 flex flex-wrap items-center gap-3 text-xs text-cafe-muted"><strong class="text-cafe">ROTI MULAI 10K</strong><span>·</span><span>Dine in & takeaway</span></div>
      </div>
      <div class="relative mx-auto w-full max-w-lg px-3 pb-5 sm:px-6">
        <img class="h-[350px] w-full rounded-[48%_48%_18px_18px] object-cover shadow-[0_18px_55px_rgba(64,40,25,.10)] sm:h-[500px]" src={photo('photo-1555507036-ab1f4038808a', 1000)} alt="Aneka pastry dan croissant yang baru dipanggang" fetchpriority="high" />
        <div class="absolute bottom-9 left-0 rounded-2xl bg-[#fffdf6] px-5 py-3 shadow-xl sm:left-2"><strong class="block font-display text-lg">Made for your moment.</strong><span class="text-xs text-cafe-muted">Freshly baked, every day.</span></div>
      </div>
    </div>
  </section>

  <section id="menu" class="bg-[#fffdf7] px-4 py-16 sm:px-6 sm:py-20">
    <div class="mx-auto max-w-6xl">
      <div class="mx-auto mb-9 max-w-xl text-center">
        <p class="text-[11px] font-bold uppercase tracking-[.2em] text-[#98703c]">Something delicious</p>
        <h2 class="mt-2 font-display text-4xl font-bold tracking-tight sm:text-5xl">Temukan favoritmu.</h2>
        <p class="mt-3 text-sm leading-6 text-cafe-muted">Dari gigitan pertama sampai tegukan terakhir, selalu ada yang pas untuk harimu.</p>
      </div>
      <div class="mb-8 flex flex-wrap justify-center gap-2" role="group" aria-label="Filter kategori menu">
        {#each filters as filter}
          <button class="min-h-11 rounded-full border px-5 text-xs font-semibold transition" class:border-cafe={activeFilter === filter} class:bg-cafe={activeFilter === filter} class:text-[#fff5dc]={activeFilter === filter} class:border-[#e9dcc0]={activeFilter !== filter} class:text-cafe-soft={activeFilter !== filter} aria-pressed={activeFilter === filter} onclick={() => activeFilter = filter}>{filter}</button>
        {/each}
      </div>
      <div class="grid grid-cols-2 gap-3 sm:gap-5 lg:grid-cols-4">
        {#each visibleItems as item}
          <article class="overflow-hidden rounded-2xl border border-[#e9dcc0] bg-white transition duration-200 hover:-translate-y-1 hover:shadow-[0_18px_55px_rgba(64,40,25,.10)]">
            <img class="h-32 w-full object-cover sm:h-44" src={photo(item.image, 700)} alt={item.alt} loading="lazy" />
            <div class="p-3 sm:p-4"><p class="text-[9px] font-bold uppercase tracking-[.14em] text-[#a87537]">{item.category}</p><h3 class="mt-1 font-display text-base font-bold sm:text-lg">{item.name}</h3><p class="mt-1 min-h-[42px] text-[10px] leading-5 text-cafe-muted sm:text-xs">{item.description}</p><p class="mt-3 text-xs font-bold sm:text-sm">{item.price}</p><button type="button" class="mt-3 inline-flex min-h-10 w-full items-center justify-center rounded-full bg-cafe px-3 text-[11px] font-bold text-[#fff9e8] transition hover:bg-cafe-soft" onclick={() => addToCart(item.name)}>Tambah ke Pesanan +</button></div>
          </article>
        {/each}
      </div>
      <section class="mt-10 rounded-3xl border border-[#e9dcc0] bg-[#fffaf0] p-5 sm:p-7" aria-labelledby="cart-heading">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div><p class="text-[10px] font-bold uppercase tracking-[.18em] text-[#98703c]">Pesanan kamu</p><h3 id="cart-heading" class="mt-1 font-display text-2xl font-bold">Keranjang menu</h3></div>
          <span class="rounded-full bg-[#efe2c7] px-4 py-2 text-xs font-bold text-cafe">{cartCount} item</span>
        </div>
        {#if cartItems.length === 0}
          <p class="mt-5 text-sm text-cafe-muted">Belum ada menu yang dipilih. Tekan “Tambah ke Pesanan” pada menu favoritmu.</p>
        {:else}
          <div class="mt-4 divide-y divide-[#e9dcc0]">
            {#each cartItems as item}
              <div class="flex flex-wrap items-center justify-between gap-3 py-3">
                <div class="min-w-0 flex-1"><p class="text-sm font-bold">{item.name}</p><p class="mt-1 text-xs text-cafe-muted">{rupiah(item.amount)} × {item.quantity}</p></div>
                <div class="flex items-center gap-2"><button type="button" class="min-h-10 min-w-10 rounded-full border border-[#cdb98d] text-lg" aria-label={'Kurangi ' + item.name} onclick={() => removeFromCart(item.name)}>−</button><span class="w-5 text-center text-sm font-bold">{item.quantity}</span><button type="button" class="min-h-10 min-w-10 rounded-full border border-[#cdb98d] text-lg" aria-label={'Tambah ' + item.name} onclick={() => addToCart(item.name)}>+</button></div>
                <p class="w-full text-right text-sm font-bold sm:w-auto">{rupiah(item.amount * item.quantity)}</p>
              </div>
            {/each}
          </div>
          <div class="mt-4 flex items-center justify-between border-t border-[#d9c8a7] pt-4"><span class="text-sm font-semibold">Total pembayaran</span><strong class="font-display text-2xl">{rupiah(cartTotal)}</strong></div>
          <button type="button" class="mt-5 min-h-12 w-full rounded-full bg-cafe px-6 text-sm font-bold text-[#fff9e8] transition hover:bg-cafe-soft disabled:cursor-not-allowed disabled:opacity-50" disabled={cartCount === 0} onclick={orderAtCashier}>Pesan di Kasir</button>
          <p class="mt-3 text-center text-[11px] leading-5 text-cafe-muted">Pesanan akan dibuatkan nomor antrean. Pembayaran dilakukan langsung di kasir menggunakan tunai atau QRIS.</p>
        {/if}
      </section>
      {#if ticket}
        <section class="mt-6 rounded-3xl border-2 border-dashed border-[#b68b4f] bg-[#fffaf0] p-6 text-center sm:p-8" aria-live="polite">
          <p class="text-[10px] font-bold uppercase tracking-[.2em] text-[#98703c]">Tiket pesanan MadCafe</p>
          <h3 class="mt-2 font-display text-3xl font-bold">Nomor Antrean</h3>
          <p class="mt-2 font-display text-6xl font-bold tracking-wider text-[#a87537]">{ticket.number}</p>
          <div class="mx-auto mt-5 max-w-md divide-y divide-[#e9dcc0] border-y border-[#e9dcc0] text-left">
            {#each ticket.items as item}
              <div class="flex justify-between gap-4 py-3 text-sm"><span>{item.name} × {item.quantity}</span><strong>{rupiah(item.amount * item.quantity)}</strong></div>
            {/each}
          </div>
          <div class="mx-auto mt-4 flex max-w-md items-center justify-between gap-4"><span class="text-sm font-semibold">Total yang harus dibayar</span><strong class="font-display text-2xl">{rupiah(ticket.total)}</strong></div>
          <p class="mt-5 text-sm font-semibold">Silakan tunjukkan nomor antrean ini kepada kasir.</p>
          <p class="mt-1 text-xs text-cafe-muted">Pembayaran: tunai atau QRIS di kasir.</p>
        </section>
      {/if}
      <p class="mt-6 text-center text-[11px] text-[#887762]">*Harga dan pilihan menu di atas merupakan contoh awal. Silakan konfirmasi sebelum dipublikasikan.</p>
    </div>
  </section>

  <section id="story" class="bg-cream px-4 py-16 sm:px-6 sm:py-20">
    <div class="mx-auto grid max-w-6xl items-center gap-9 md:grid-cols-2 md:gap-16">
      <div class="grid grid-cols-2 items-center gap-3 sm:gap-4">
        <img class="h-48 w-full rounded-2xl object-cover sm:h-64" src={photo('photo-1442512595331-e89e73853f31', 700)} alt="Barista menyiapkan kopi" loading="lazy" />
        <img class="mt-7 h-48 w-full rounded-2xl object-cover sm:mt-12 sm:h-64" src={photo('photo-1554118811-1e0d58224f24', 700)} alt="Suasana interior coffee shop" loading="lazy" />
      </div>
      <div>
        <p class="text-[11px] font-bold uppercase tracking-[.2em] text-[#98703c]">Your everyday pause</p>
        <h2 class="mt-3 font-display text-4xl font-bold leading-tight tracking-tight sm:text-[46px]">Ruang kecil untuk menikmati hari.</h2>
        <p class="mt-5 text-sm leading-7 text-[#735e49]">MadCafe hadir untuk menemani rutinitasmu dengan pilihan roti, kue, kopi, dan teh. Mampir untuk menikmati suasana, atau bawa pulang sesuatu yang enak.</p>
        <p class="mt-3 text-sm leading-7 text-[#735e49]">Datang sendiri, bertemu teman, atau sekadar mengambil kopi sebelum kembali beraktivitas. You're always welcome here.</p>
        <div class="mt-7 flex flex-wrap gap-7"><div><strong class="block font-display text-2xl">Fresh</strong><span class="text-xs text-cafe-muted">Bakery favorites</span></div><div><strong class="block font-display text-2xl">Warm</strong><span class="text-xs text-cafe-muted">Cozy moments</span></div><div><strong class="block font-display text-2xl">Easy</strong><span class="text-xs text-cafe-muted">Dine in / takeaway</span></div></div>
      </div>
    </div>
  </section>

  <section id="order" class="bg-cafe px-4 py-16 text-[#fff4d9] sm:px-6 sm:py-20">
    <div class="mx-auto max-w-6xl">
      <div class="mx-auto mb-9 max-w-xl text-center"><p class="text-[11px] font-bold uppercase tracking-[.2em] text-[#e0bd78]">Easy does it</p><h2 class="mt-2 font-display text-4xl font-bold sm:text-5xl">Ngopi di sini, atau pesan dari mana saja.</h2><p class="mt-3 text-sm leading-6 text-[#d2bea0]">Pilih cara yang paling nyaman buatmu. Tautan toko resmi perlu ditambahkan sebelum website tayang.</p></div>
      <div class="grid gap-3 md:grid-cols-3">
        {#each ['GrabFood', 'GoFood', 'ShopeeFood'] as service, i}
          <div class="rounded-2xl border border-white/20 bg-white/[.04] p-6"><p class="font-display text-2xl text-[#edcf8c]">0{i + 1} /</p><h3 class="mt-2 font-display text-xl font-bold">{service}</h3><p class="mt-2 text-xs leading-6 text-[#d2bea0]">Pesan menu MadCafe melalui {service}. Tautan toko resmi perlu ditambahkan.</p></div>
        {/each}
      </div>
      <div class="mt-7 flex flex-wrap justify-center gap-2">{#each ['✓ Dine In', '✓ Take Away', '✓ Cash', '✓ QRIS', '✓ Hot & Iced'] as feature}<span class="rounded-full border border-white/25 px-4 py-2 text-[11px] text-[#f4e4c3]">{feature}</span>{/each}</div>
    </div>
  </section>

  <section id="visit" class="bg-[#fffdf6] px-4 py-16 sm:px-6 sm:py-20">
    <div class="mx-auto grid max-w-6xl items-center gap-8 md:grid-cols-[.9fr_1.1fr] md:gap-12">
      <div><p class="text-[11px] font-bold uppercase tracking-[.2em] text-[#98703c]">Come say hello</p><h2 class="mt-3 font-display text-4xl font-bold leading-tight sm:text-[43px]">Temui kami di SCBD.</h2><p class="mt-5 font-bold leading-7">Jl. Jend. Sudirman No. 40, SCBD,<br />Jakarta Selatan</p><p class="mt-2 text-sm leading-7 text-cafe-muted">Mampir untuk dine in atau ambil pesananmu untuk dinikmati di perjalanan.</p><div class="mt-6 flex flex-wrap gap-3"><a href={directions} target="_blank" rel="noopener noreferrer" class="inline-flex min-h-12 items-center rounded-full bg-cafe px-6 text-sm font-bold text-[#fff9e8] hover:bg-cafe-soft">Petunjuk Arah ↗</a><a href="#order" class="inline-flex min-h-12 items-center rounded-full border border-[#cdb98d] px-6 text-sm font-bold text-cafe hover:bg-cream">Cara Pesan</a></div></div>
      <iframe class="h-[290px] w-full rounded-2xl border-0 sm:h-[340px]" title="Peta lokasi MadCafe di SCBD Jakarta Selatan" loading="lazy" src={mapEmbed} referrerpolicy="no-referrer-when-downgrade"></iframe>
    </div>
  </section>
</main>

<footer class="bg-[#2d1c12] px-4 py-8 text-[#e9d9b9] sm:px-6">
  <div class="mx-auto flex max-w-6xl flex-col justify-between gap-5 sm:flex-row sm:items-center"><div><p class="font-display text-2xl font-bold text-[#fff2d0]">MadCafe.</p><p class="mt-1 text-[11px] text-[#bca98a]">Fresh bakes. Good days. Made with warmth.</p></div><nav class="flex gap-5 text-xs" aria-label="Navigasi footer"><a href="#menu">Menu</a><a href="#order">Order</a><a href="#visit">Lokasi</a></nav></div>
  <p class="mx-auto mt-6 max-w-6xl border-t border-white/10 pt-4 text-center text-[10px] text-[#a99474]">© {new Date().getFullYear()} MadCafe. All rights reserved.</p>
</footer>