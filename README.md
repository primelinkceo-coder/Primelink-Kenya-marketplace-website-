export default function PrimeLinkKenyaWebsite() { const listings = [ { title: 'Modern 1BR Apartment', price: 'Ksh 18,000', location: 'Roysambu, Nairobi', image: 'https://images.unsplash.com/photo-1522708323590-d24dbb6b0267?q=80&w=1200&auto=format&fit=crop', }, { title: 'Prime Residential Plot', price: 'Ksh 850,000', location: 'Kitengela', image: 'https://images.unsplash.com/photo-1500382017468-9049fed747ef?q=80&w=1200&auto=format&fit=crop', }, { title: 'Toyota Axio 2017', price: 'Ksh 1.2M', location: 'Nairobi CBD', image: 'https://images.unsplash.com/photo-1494976388531-d1058494cdd8?q=80&w=1200&auto=format&fit=crop', }, ];

const services = [ { title: 'Houses & Rentals', desc: 'Bedsitters, apartments, maisonettes and commercial rentals across Nairobi.', icon: '🏠', }, { title: 'Plots & Land', desc: 'Verified residential, commercial and investment plots.', icon: '🌍', }, { title: 'Cars for Sale', desc: 'Connect with trusted car sellers and buyers quickly.', icon: '🚗', }, { title: 'Commercial Spaces', desc: 'Find offices, shops and strategic business locations.', icon: '🏢', }, ];

return ( <div className="min-h-screen bg-white text-slate-900 font-sans"> {/* Floating WhatsApp Button */} <a
href="https://wa.me/254720548561"
target="_blank"
rel="noopener noreferrer"
className="fixed bottom-6 right-6 z-50 bg-green-500 hover:bg-green-600 text-white px-5 py-3 rounded-full shadow-2xl font-semibold transition"
> WhatsApp Us </a>

{/* Navbar */}
  <header className="border-b bg-white sticky top-0 z-40">
    <div className="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between">
      <div>
        <h1 className="text-2xl font-black tracking-wide text-blue-700">
          PRIME LINK KENYA
        </h1>
        <p className="text-xs text-slate-500 tracking-[3px]">
          CONNECTING OPPORTUNITIES
        </p>
      </div>

      <nav className="hidden md:flex gap-8 text-sm font-medium">
        <a href="#home" className="hover:text-blue-700">
          Home
        </a>
        <a href="#services" className="hover:text-blue-700">
          Services
        </a>
        <a href="#listings" className="hover:text-blue-700">
          Listings
        </a>
        <a href="#about" className="hover:text-blue-700">
          About
        </a>
        <a href="#contact" className="hover:text-blue-700">
          Contact
        </a>
      </nav>
    </div>
  </header>

  {/* Hero Section */}
  <section
    id="home"
    className="relative overflow-hidden bg-gradient-to-r from-blue-950 to-blue-700 text-white"
  >
    <div className="max-w-7xl mx-auto px-6 py-24 grid md:grid-cols-2 gap-12 items-center">
      <div>
        <p className="uppercase tracking-[4px] text-blue-200 mb-4 text-sm">
          Nairobi Marketplace Company
        </p>

        <h2 className="text-5xl md:text-6xl font-black leading-tight mb-6">
          Connecting Buyers & Sellers Across Kenya
        </h2>

        <p className="text-lg text-blue-100 leading-relaxed mb-8">
          Prime Link Kenya helps clients connect with verified houses,
          plots, commercial spaces and cars through one trusted
          marketplace platform.
        </p>

        <div className="flex flex-wrap gap-4">
          <a
            href="#listings"
            className="bg-white text-blue-800 px-6 py-3 rounded-xl font-bold shadow-lg hover:scale-105 transition"
          >
            Browse Listings
          </a>

          <a
            href="https://wa.me/254720548561"
            target="_blank"
            rel="noopener noreferrer"
            className="border border-white px-6 py-3 rounded-xl font-semibold hover:bg-white hover:text-blue-800 transition"
          >
            Chat on WhatsApp
          </a>
        </div>
      </div>

      <div>
        <img
          src="https://images.unsplash.com/photo-1511818966892-d7d671e672a2?q=80&w=1200&auto=format&fit=crop"
          alt="Prime Link Kenya"
          className="rounded-3xl shadow-2xl object-cover h-[500px] w-full"
        />
      </div>
    </div>
  </section>

  {/* Services */}
  <section id="services" className="py-20 bg-slate-50">
    <div className="max-w-7xl mx-auto px-6">
      <div className="text-center mb-14">
        <h3 className="text-4xl font-black text-blue-900 mb-4">
          Our Services
        </h3>
        <p className="text-slate-600 max-w-2xl mx-auto">
          We connect people to trusted opportunities in real estate,
          vehicles and commercial investments.
        </p>
      </div>

      <div className="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
        {services.map((service, index) => (
          <div
            key={index}
            className="bg-white rounded-3xl p-8 shadow-md hover:shadow-2xl transition"
          >
            <div className="text-5xl mb-5">{service.icon}</div>
            <h4 className="text-xl font-bold text-blue-900 mb-3">
              {service.title}
            </h4>
            <p className="text-slate-600 leading-relaxed">
              {service.desc}
            </p>
          </div>
        ))}
      </div>
    </div>
  </section>

  {/* Listings */}
  <section id="listings" className="py-20 bg-white">
    <div className="max-w-7xl mx-auto px-6">
      <div className="flex flex-col md:flex-row justify-between items-start md:items-center mb-12 gap-4">
        <div>
          <h3 className="text-4xl font-black text-blue-900 mb-2">
            Featured Listings
          </h3>
          <p className="text-slate-600">
            Verified opportunities across Nairobi and beyond.
          </p>
        </div>

        <a
          href="https://wa.me/254720548561"
          target="_blank"
          rel="noopener noreferrer"
          className="bg-blue-700 text-white px-5 py-3 rounded-xl font-semibold hover:bg-blue-800"
        >
          Submit Your Listing
        </a>
      </div>

      <div className="grid md:grid-cols-3 gap-8">
        {listings.map((listing, index) => (
          <div
            key={index}
            className="rounded-3xl overflow-hidden shadow-lg hover:shadow-2xl transition bg-white border"
          >
            <img
              src={listing.image}
              alt={listing.title}
              className="h-64 w-full object-cover"
            />

            <div className="p-6">
              <h4 className="text-2xl font-bold text-blue-900 mb-2">
                {listing.title}
              </h4>

              <p className="text-blue-700 font-bold text-lg mb-2">
                {listing.price}
              </p>

              <p className="text-slate-500 mb-5">📍 {listing.location}</p>

              <a
                href="https://wa.me/254720548561"
                target="_blank"
                rel="noopener noreferrer"
                className="block text-center bg-blue-700 text-white py-3 rounded-xl font-semibold hover:bg-blue-800"
              >
                Inquire on WhatsApp
              </a>
            </div>
          </div>
        ))}
      </div>
    </div>
  </section>

  {/* About */}
  <section id="about" className="py-20 bg-blue-950 text-white">
    <div className="max-w-6xl mx-auto px-6 grid md:grid-cols-2 gap-14 items-center">
      <div>
        <img
          src="https://images.unsplash.com/photo-1486406146926-c627a92ad1ab?q=80&w=1200&auto=format&fit=crop"
          alt="About Prime Link Kenya"
          className="rounded-3xl shadow-2xl"
        />
      </div>

      <div>
        <p className="uppercase tracking-[4px] text-blue-300 mb-4 text-sm">
          About Prime Link Kenya
        </p>

        <h3 className="text-4xl font-black mb-6 leading-tight">
          Building Kenya’s Most Trusted Marketplace Network
        </h3>

        <p className="text-blue-100 leading-relaxed mb-6 text-lg">
          Prime Link Kenya is a Nairobi-based marketplace company focused
          on connecting buyers and sellers through verified opportunities
          in housing, land, commercial spaces and vehicles.
        </p>

        <div className="grid grid-cols-2 gap-6 mt-10">
          <div className="bg-blue-900 rounded-2xl p-6">
            <h4 className="font-bold text-3xl mb-2">100%</h4>
            <p className="text-blue-200">Client Focused</p>
          </div>

          <div className="bg-blue-900 rounded-2xl p-6">
            <h4 className="font-bold text-3xl mb-2">24/7</h4>
            <p className="text-blue-200">WhatsApp Support</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  {/* Contact */}
  <section id="contact" className="py-20 bg-slate-50">
    <div className="max-w-5xl mx-auto px-6 text-center">
      <h3 className="text-4xl font-black text-blue-900 mb-4">
        Contact Prime Link Kenya
      </h3>

      <p className="text-slate-600 mb-12 text-lg">
        Ready to find your next opportunity? Reach out today.
      </p>

      <div className="grid md:grid-cols-3 gap-8">
        <div className="bg-white rounded-3xl p-8 shadow-md">
          <div className="text-4xl mb-4">📞</div>
          <h4 className="font-bold text-xl mb-2">Phone</h4>
          <p className="text-slate-600">0720548561</p>
        </div>

        <div className="bg-white rounded-3xl p-8 shadow-md">
          <div className="text-4xl mb-4">📧</div>
          <h4 className="font-bold text-xl mb-2">Email</h4>
          <p className="text-slate-600 break-all">
            primelinkc.e.o@gmail.com
          </p>
        </div>

        <div className="bg-white rounded-3xl p-8 shadow-md">
          <div className="text-4xl mb-4">📍</div>
          <h4 className="font-bold text-xl mb-2">Location</h4>
          <p className="text-slate-600">Nairobi, Kenya</p>
        </div>
      </div>

      <div className="mt-12">
        <a
          href="https://wa.me/254720548561"
          target="_blank"
          rel="noopener noreferrer"
          className="inline-block bg-green-500 hover:bg-green-600 text-white px-8 py-4 rounded-2xl text-lg font-bold shadow-xl"
        >
          Start Chat on WhatsApp
        </a>
      </div>
    </div>
  </section>

  {/* Footer */}
  <footer className="bg-blue-950 text-blue-100 py-8 text-center">
    <div className="max-w-7xl mx-auto px-6">
      <h4 className="text-2xl font-black mb-2">PRIME LINK KENYA</h4>
      <p className="text-blue-300 mb-4">
        Connecting Buyers & Sellers Across Kenya
      </p>

      <p className="text-sm text-blue-400">
        © 2026 Prime Link Kenya. All rights reserved.
      </p>
    </div>
  </footer>
</div>

); }
