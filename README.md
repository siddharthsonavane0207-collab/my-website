<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Sharvin Enterprise - Cyber & Digital Service Center</title>
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Moving Background CSS -->
  <style>
    body {
      background: linear-gradient(-45deg, #0f172a, #064e3b, #022c22, #111827);
      background-size: 400% 400%;
      animation: gradientMove 15s ease infinite;
      color: #e5e7eb;
    }

    @keyframes gradientMove {
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }

    /* Floating dots background */
    .dots::before {
      content: "";
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background-image: radial-gradient(#10b981 1px, transparent 1px);
      background-size: 40px 40px;
      opacity: 0.1;
      animation: moveDots 20s linear infinite;
      z-index: -1;
    }

    @keyframes moveDots {
      from { background-position: 0 0; }
      to { background-position: 200px 200px; }
    }

    /* Image Slider */
    .slider {
      position: relative;
      overflow: hidden;
      border-radius: 20px;
      box-shadow: 0 10px 40px rgba(0,0,0,0.6);
    }
    .slides {
      display: flex;
      width: 300%;
      animation: slide 12s infinite;
    }
    .slides img {
      width: 100%;
    }

    @keyframes slide {
      0% { transform: translateX(0%); }
      33% { transform: translateX(0%); }
      40% { transform: translateX(-100%); }
      66% { transform: translateX(-100%); }
      73% { transform: translateX(-200%); }
      100% { transform: translateX(-200%); }
    }
  </style>
</head>

<body class="dots">

  <!-- Navbar -->
  <header class="bg-black/60 backdrop-blur shadow fixed w-full z-50">
    <div class="max-w-7xl mx-auto px-6 py-3 flex justify-between items-center">
      <div class="flex items-center gap-3">
        <img src=""logo.png.jpeg"" alt="Sharvin Enterprise Logo" class="h-12 w-12 rounded-lg" />
        <h1 class="text-xl font-bold text-emerald-400">Sharvin Enterprise</h1>
      </div>
      <nav class="space-x-6 hidden md:block">
        <a href="#home" class="hover:text-emerald-400">Home</a>
        <a href="#about" class="hover:text-emerald-400">About</a>
        <a href="#services" class="hover:text-emerald-400">Services</a>
        <a href="#contact" class="hover:text-emerald-400">Contact</a>
      </nav>
    </div>
  </header>

  <!-- Hero Section -->
  <section id="home" class="pt-32 pb-20">
    <div class="max-w-7xl mx-auto px-6 grid md:grid-cols-2 gap-10 items-center">
      <div>
        <h2 class="text-4xl md:text-5xl font-bold mb-4 text-emerald-400">Sharvin Enterprise</h2>
        <p class="text-lg mb-6">Cyber & Digital Service Center </p>
        <a href="#contact" class="bg-emerald-600 text-white px-6 py-3 rounded-xl font-semibold shadow hover:bg-emerald-700">Contact Us</a>
      </div>

      <!-- Moving Image Slider -->
      <div class="slider">
        <div class="slides">
          <img src="https://images.unsplash.com/photo-1527430253228-e93688616381" />
          <img src="https://images.unsplash.com/photo-1519389950473-47ba0277781c" />
          <img src="https://images.unsplash.com/photo-1504384308090-c894fdcc538d" />
        </div>
      </div>
    </div>
  </section>

  <!-- About Section -->
  <section id="about" class="py-16 bg-black/40 backdrop-blur">
    <div class="max-w-7xl mx-auto px-6 grid md:grid-cols-2 gap-10 items-center">
      <div>
        <h3 class="text-3xl font-bold mb-4 text-emerald-400">About Us</h3>
        <p class="text-gray-300">Sharvin Enterprise is a trusted Cyber & Digital Service Center in Bengaluru. We provide internet services, government document services, and online solutions with fast and reliable support.</p>
      </div>
      <div class="bg-white/10 p-6 rounded-2xl shadow backdrop-blur">
        <ul class="space-y-3 text-gray-200">
          <li>✔ Reliable Digital Services</li>
          <li>✔ Government Certificate Assistance</li>
          <li>✔ Internet & Marketing Solutions</li>
        </ul>
      </div>
    </div>
  </section>

  <!-- Services Section -->
  <section id="services" class="py-16">
    <div class="max-w-7xl mx-auto px-6">
      <h3 class="text-3xl font-bold text-center mb-10 text-emerald-400">Our Services</h3>
      <div class="grid md:grid-cols-3 gap-6">
        <div class="bg-white/10 p-5 rounded-xl shadow">Aadhar Correction</div>
        <div class="bg-white/10 p-5 rounded-xl shadow">PAN Card Services</div>
        <div class="bg-white/10 p-5 rounded-xl shadow">Voter ID Services</div>
        <div class="bg-white/10 p-5 rounded-xl shadow">Ayushman Card</div>
        <div class="bg-white/10 p-5 rounded-xl shadow">E-Shram Registration</div>
        <div class="bg-white/10 p-5 rounded-xl shadow">RTC Services</div>
        <div class="bg-white/10 p-5 rounded-xl shadow">HSRP Number Plate</div>
        <div class="bg-white/10 p-5 rounded-xl shadow">Caste & Income Certificate</div>
        <div class="bg-white/10 p-5 rounded-xl shadow">Widow Pension</div>
        <div class="bg-white/10 p-5 rounded-xl shadow">Passport & Police Verification</div>
        <div class="bg-white/10 p-5 rounded-xl shadow">Student Bus Pass</div>
        <div class="bg-white/10 p-5 rounded-xl shadow">EPFO Claim</div>
        <div class="bg-white/10 p-5 rounded-xl shadow">2 & 4 Wheeler Loan</div>
        <div class="bg-white/10 p-5 rounded-xl shadow">Personal Loan</div>
        <div class="bg-white/10 p-5 rounded-xl shadow">Train & Flight Ticket Booking</div>
        <div class="bg-white/10 p-5 rounded-xl shadow">Passport Photo & Employment Certificate</div>
      </div>
    </div>
  </section>

  <!-- Contact Section -->
  <section id="contact" class="py-16 bg-black/40 backdrop-blur">
    <div class="max-w-7xl mx-auto px-6 grid md:grid-cols-2 gap-10">
      <div>
        <h3 class="text-3xl font-bold mb-4 text-emerald-400">Contact Us</h3>
        <p class="text-gray-300">📞 Phone: <strong>7022969289 Kannada</strong></p>
        <p class="text-gray-300">✉ Email: sharvinroopa@gmail.com</p>
        <p class="text-gray-300">📍 Address: Shri Benaka Enclave, Thotada Guddadhalli Village, Bengaluru, Karnataka 560073, India</p>
      </div>
      <div class="bg-white/10 p-6 rounded-2xl shadow backdrop-blur">
        <form class="space-y-4">
          <input type="text" placeholder="Your Name" class="w-full p-3 border rounded-xl bg-black/30" />
          <input type="email" placeholder="Your Email" class="w-full p-3 border rounded-xl bg-black/30" />
          <textarea placeholder="Your Message" class="w-full p-3 border rounded-xl bg-black/30"></textarea>
          <button class="bg-emerald-600 text-white px-6 py-3 rounded-xl hover:bg-emerald-700">Send Message</button>
        </form>
      </div>
    </div>
  </section>

  <!-- Footer -->
  <footer class="bg-black text-white py-6 text-center">
    <p>© 2026 Sharvin Enterprise. All Rights Reserved.</p>
  </footer>

</body>
</html>
