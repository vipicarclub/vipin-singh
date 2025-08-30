# vipin-singh
create car rental sarvise
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>VIP CAR CLUB - Premium Car Rentals</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" integrity="sha512-iecdLmaskl7CVkqkXNQ/ZH/XLlvWZOJyj7Yy7tcenmpD1ypASozpmT/E0iPtmFIB46ZmdtAc9eNBvH0H/ZpiBw==" crossorigin="anonymous" referrerpolicy="no-referrer" />
    <style>
        .booking-confirmation {
            background-color: #f0fff0;
            border: 1px solid #c3e6cb;
            color: #155724;
            padding: 15px;
            border-radius: 5px;
            margin-bottom: 20px;
        }
        
        .hero-bg {
            background-image: linear-gradient(rgba(0, 0, 0, 0.5), rgba(0, 0, 0, 0.5)), url('https://images.unsplash.com/photo-1503376780353-7e6692767b70?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2070&q=80');
            background-size: cover;
            background-position: center;
        }
        
        .booking-card {
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
        }
        
        .car-card:hover {
            transform: translateY(-5px);
            transition: all 0.3s ease;
        }
        
        .testimonial-card {
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
        }
        
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        
        .fade-in {
            animation: fadeIn 1s ease-in;
        }
    </style>
</head>
<body class="bg-gray-100 font-sans">
    <!-- Navigation -->
    <nav class="bg-white shadow-lg sticky top-0 z-50">
        <div class="container mx-auto px-4 py-3 flex justify-between items-center">
            <div class="flex items-center space-x-2">
                <i class="fas fa-car text-red-600 text-2xl"></i>
                <span class="text-xl font-bold text-red-600">VIP CAR CLUB</span>
            </div>
            <div class="hidden md:flex space-x-8">
                <a href="#" class="text-gray-800 hover:text-blue-600 font-medium">Home</a>
                <a href="#vehicles" class="text-gray-800 hover:text-blue-600 font-medium">Vehicles</a>
                <a href="#how-it-works" class="text-gray-800 hover:text-blue-600 font-medium">How It Works</a>
                <a href="#testimonials" class="text-gray-800 hover:text-blue-600 font-medium">Testimonials</a>
                <a href="#contact" class="text-gray-800 hover:text-blue-600 font-medium">Contact</a>
            </div>
            <div class="flex items-center space-x-4">
                <button class="bg-red-600 text-white px-4 py-2 rounded-md hover:bg-red-700 transition">
                    Sign In
                </button>
                <button class="md:hidden text-gray-800">
                    <i class="fas fa-bars text-xl"></i>
                </button>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="hero-bg text-white h-screen flex items-center fade-in">
        <div class="container mx-auto px-4">
            <div class="max-w-2xl">
                <h1 class="text-4xl md:text-6xl font-bold mb-4">VIP Car Rentals Experience</h1>
                <p class="text-xl mb-8">Choose from our fleet of luxury and economy vehicles. Hourly, daily, or weekly rentals available.</p>
                <div class="flex space-x-4">
                    <button class="bg-blue-600 hover:bg-blue-700 text-white px-6 py-3 rounded-md font-medium transition">
                        Book Now
                    </button>
                    <button class="bg-transparent border-2 border-white hover:bg-white hover:text-gray-900 text-white px-6 py-3 rounded-md font-medium transition">
                        Learn More
                    </button>
                </div>
            </div>
        </div>
    </section>

    <!-- Booking Widget -->
    <section class="container mx-auto px-4 -mt-20 relative z-10">
        <div class="booking-confirmation">
            <div class="font-bold">🚗 VIP Car Club Booking Request</div>
            <div class="mt-2">👤 Name / नाम: Rahul Sharma</div>
            <div>📞 Phone / मोबाइल: 9876543210</div>
            <div>🚘 Car / गाड़ी: Defender</div>
            <div>📅 Pickup Date / लेने की तारीख: 2025-09-02</div>
            <div>📅 Return Date / लौटाने की तारीख: 2025-09-04</div>
            <div class="mt-2">✅ Our team will confirm shortly / हमारी टीम जल्दी ही कन्फ़र्म करेगी।</div>
        </div>
        
        <form id="bookingForm" method="POST" action="/submit-booking" class="bg-white booking-card rounded-xl p-6 shadow-lg">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-4">
                <div>
                    <label class="block text-gray-700 mb-2">Pick-Up Location</label>
                    <div class="relative">
                        <input type="text" name="pickup_location" class="w-full p-3 border border-gray-300 rounded-md" placeholder="City or Airport" required>
                        <i class="fas fa-map-marker-alt absolute right-3 top-3 text-gray-400"></i>
                    </div>
                </div>
                <div>
                    <label class="block text-gray-700 mb-2">Pick-Up Date</label>
                    <div class="relative">
                        <input type="date" name="pickup_date" class="w-full p-3 border border-gray-300 rounded-md" required>
                        <i class="fas fa-calendar-alt absolute right-3 top-3 text-gray-400"></i>
                    </div>
                </div>
                <div>
                    <label class="block text-gray-700 mb-2">Return Date</label>
                    <div class="relative">
                        <input type="date" name="return_date" class="w-full p-3 border border-gray-300 rounded-md" required>
                        <i class="fas fa-calendar-alt absolute right-3 top-3 text-gray-400"></i>
                    </div>
                </div>
                <div class="flex items-end">
                    <button type="submit" class="w-full bg-blue-600 hover:bg-blue-700 text-white p-3 rounded-md font-medium transition">
                        Search Vehicles
                    </button>
                </div>
            </div>
        </form>
    </section>

    <!-- Vehicle Showcase -->
    <section id="vehicles" class="py-16 bg-gray-50">
        <div class="container mx-auto px-4">
            <div class="text-center mb-12">
                <h2 class="text-3xl font-bold text-gray-800 mb-2">Our Vehicle Fleet</h2>
                <p class="text-gray-600 max-w-2xl mx-auto">Choose from our wide selection of vehicles to suit your needs and budget</p>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- Baleno -->
                <div class="bg-white rounded-xl overflow-hidden shadow-md car-card transition">
                    <img src="https://cdn.pixabay.com/photo/2018/05/01/22/23/maruti-baleno-3369094_1280.jpg" alt="Baleno" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <h3 class="text-xl font-bold text-gray-800">Maruti Baleno</h3>
                        <p class="text-gray-600 mb-4">Compact and stylish hatchback</p>
                        <div class="flex justify-between items-center border-t border-gray-200 pt-4">
                            <span class="text-2xl font-bold text-blue-600">₹2,200</span>
                            <button class="bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-md transition book-now" onclick="openBookingForm('Maruti Baleno')">Book Now</button>
                        </div>
                    </div>
                </div>

                <!-- Fronx -->
                <div class="bg-white rounded-xl overflow-hidden shadow-md car-card transition">
                    <img src="https://cdn.pixabay.com/photo/2021/09/23/15/51/honda-6647064_1280.jpg" alt="Fronx" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <h3 class="text-xl font-bold text-gray-800">Tata Fronx</h3>
                        <p class="text-gray-600 mb-4">Stylish and premium SUV</p>
                        <div class="flex justify-between items-center border-t border-gray-200 pt-4">
                            <span class="text-2xl font-bold text-blue-600">₹2,600</span>
                            <button class="bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-md transition book-now" onclick="openBookingForm('Tata Fronx')">Book Now</button>
                        </div>
                    </div>
                </div>

                <!-- Brezza -->
                <div class="bg-white rounded-xl overflow-hidden shadow-md car-card transition">
                    <img src="https://cdn.pixabay.com/photo/2019/12/11/13/40/suzuki-4682417_1280.jpg" alt="Brezza" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <h3 class="text-xl font-bold text-gray-800">Maruti Brezza</h3>
                        <p class="text-gray-600 mb-4">Compact SUV with modern features</p>
                        <div class="flex justify-between items-center border-t border-gray-200 pt-4">
                            <span class="text-2xl font-bold text-blue-600">₹2,600</span>
                            <button class="bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-md transition book-now" onclick="openBookingForm('Maruti Brezza')">Book Now</button>
                        </div>
                    </div>
                </div>

                <!-- i10 -->
                <div class="bg-white rounded-xl overflow-hidden shadow-md car-card transition">
                    <img src="https://cdn.pixabay.com/photo/2019/12/11/13/39/hyundai-i10-4682415_1280.jpg" alt="i10" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <h3 class="text-xl font-bold text-gray-800">Hyundai i10</h3>
                        <p class="text-gray-600 mb-4">Economical city car</p>
                        <div class="flex justify-between items-center border-t border-gray-200 pt-4">
                            <span class="text-2xl font-bold text-blue-600">₹2,400</span>
                            <button class="bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-md transition book-now" onclick="openBookingForm('Hyundai i10')">Book Now</button>
                        </div>
                    </div>
                </div>

                <!-- Glanza -->
                <div class="bg-white rounded-xl overflow-hidden shadow-md car-card transition">
                    <img src="https://cdn.pixabay.com/photo/2018/05/01/22/23/toyota-glanza-3369101_1280.jpg" alt="Glanza" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <h3 class="text-xl font-bold text-gray-800">Toyota Glanza</h3>
                        <p class="text-gray-600 mb-4">Stylish hatchback with comfort</p>
                        <div class="flex justify-between items-center border-t border-gray-200 pt-4">
                            <span class="text-2xl font-bold text-blue-600">₹2,200</span>
                            <button class="bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-md transition book-now" onclick="openBookingForm('Toyota Glanza')">Book Now</button>
                        </div>
                    </div>
                </div>

                <!-- Ertiga -->
                <div class="bg-white rounded-xl overflow-hidden shadow-md car-card transition">
                    <img src="https://cdn.pixabay.com/photo/2018/05/01/22/23/maruti-ertiga-3369099_1280.jpg" alt="Ertiga" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <h3 class="text-xl font-bold text-gray-800">Maruti Ertiga</h3>
                        <p class="text-gray-600 mb-4">Spacious MPV for family trips</p>
                        <div class="flex justify-between items-center border-t border-gray-200 pt-4">
                            <span class="text-2xl font-bold text-blue-600">₹5,200</span>
                            <button class="bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-md transition book-now" onclick="openBookingForm('Maruti Ertiga')">Book Now</button>
                        </div>
                    </div>
                </div>

                <!-- Swift -->
                <div class="bg-white rounded-xl overflow-hidden shadow-md car-card transition">
                    <img src="https://cdn.pixabay.com/photo/2018/05/01/22/23/maruti-swift-3369096_1280.jpg" alt="Swift" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <h3 class="text-xl font-bold text-gray-800">Maruti Swift</h3>
                        <p class="text-gray-600 mb-4">Compact and fuel-efficient</p>
                        <div class="flex justify-between items-center border-t border-gray-200 pt-4">
                            <span class="text-2xl font-bold text-blue-600">₹2,200</span>
                            <button class="bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-md transition book-now" onclick="openBookingForm('Maruti Swift')">Book Now</button>
                        </div>
                    </div>
                </div>

                <!-- Swift Dzire -->
                <div class="bg-white rounded-xl overflow-hidden shadow-md car-card transition">
                    <img src="https://cdn.pixabay.com/photo/2018/05/01/22/23/maruti-swift-dzire-3369103_1280.jpg" alt="Swift Dzire" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <h3 class="text-xl font-bold text-gray-800">Maruti Swift Dzire</h3>
                        <p class="text-gray-600 mb-4">Comfortable sedan for city and highway</p>
                        <div class="flex justify-between items-center border-t border-gray-200 pt-4">
                            <span class="text-2xl font-bold text-blue-600">₹2,200</span>
                            <button class="bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-md transition book-now" onclick="openBookingForm('Maruti Swift Dzire')">Book Now</button>
                        </div>
                    </div>
                </div>

                <!-- Venue -->
                <div class="bg-white rounded-xl overflow-hidden shadow-md car-card transition">
                    <img src="https://cdn.pixabay.com/photo/2019/06/12/12/10/hyundai-4272135_1280.jpg" alt="Venue" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <h3 class="text-xl font-bold text-gray-800">Hyundai Venue</h3>
                        <p class="text-gray-600 mb-4">Compact SUV with modern features</p>
                        <div class="flex justify-between items-center border-t border-gray-200 pt-4">
                            <span class="text-2xl font-bold text-blue-600">₹2,700</span>
                            <button class="bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-md transition book-now" onclick="openBookingForm('Hyundai Venue')">Book Now</button>
                        </div>
                    </div>
                </div>

                <!-- Enova -->
                <div class="bg-white rounded-xl overflow-hidden shadow-md car-card transition">
                    <img src="https://cdn.pixabay.com/photo/2018/05/01/22/23/toyota-innova-3369105_1280.jpg" alt="Enova" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <h3 class="text-xl font-bold text-gray-800">Toyota Enova</h3>
                        <p class="text-gray-600 mb-4">Spacious MPV for group travel</p>
                        <div class="flex justify-between items-center border-t border-gray-200 pt-4">
                            <span class="text-2xl font-bold text-blue-600">₹6,700</span>
                            <button class="bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-md transition book-now" onclick="openBookingForm('Toyota Enova')">Book Now</button>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="text-center mt-10">
                <button class="bg-white border-2 border-blue-600 text-blue-600 hover:bg-blue-600 hover:text-white px-6 py-3 rounded-md font-medium transition">
                    View All Vehicles
                </button>
            </div>
        </div>
    </section>

    <!-- How It Works -->
    <section id="how-it-works" class="py-16 bg-white">
        <div class="container mx-auto px-4">
            <div class="text-center mb-12">
                <h2 class="text-3xl font-bold text-gray-800 mb-2">How It Works</h2>
                <p class="text-gray-600 max-w-2xl mx-auto">Renting a car has never been easier with our simple 3-step process</p>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <div class="text-center p-6 rounded-xl bg-gray-50">
                    <div class="w-16 h-16 bg-blue-100 rounded-full flex items-center justify-center mx-auto mb-4">
                        <i class="fas fa-search text-blue-600 text-2xl"></i>
                    </div>
                    <h3 class="text-xl font-bold text-gray-800 mb-2">1. Choose Your Vehicle</h3>
                    <p class="text-gray-600">Browse our fleet and select the perfect vehicle for your needs</p>
                </div>
                
                <div class="text-center p-6 rounded-xl bg-gray-50">
                    <div class="w-16 h-16 bg-blue-100 rounded-full flex items-center justify-center mx-auto mb-4">
                        <i class="fas fa-calendar-check text-blue-600 text-2xl"></i>
                    </div>
                    <h3 class="text-xl font-bold text-gray-800 mb-2">2. Book Online</h3>
                    <p class="text-gray-600">Select your dates and complete the booking in minutes</p>
                </div>
                
                <div class="text-center p-6 rounded-xl bg-gray-50">
                    <div class="w-16 h-16 bg-blue-100 rounded-full flex items-center justify-center mx-auto mb-4">
                        <i class="fas fa-car text-blue-600 text-2xl"></i>
                    </div>
                    <h3 class="text-xl font-bold text-gray-800 mb-2">3. Pick Up & Drive</h3>
                    <p class="text-gray-600">Collect your vehicle at the scheduled time and enjoy your trip</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Testimonials -->
    <section id="testimonials" class="py-16 bg-gray-900 text-white">
        <div class="container mx-auto px-4">
            <div class="text-center mb-12">
                <h2 class="text-3xl font-bold mb-2">What Our Customers Say</h2>
                <p class="text-gray-300 max-w-2xl mx-auto">Hear from people who have experienced our service</p>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <div class="testimonial-card p-6 rounded-xl">
                    <div class="flex items-center mb-4">
                        <img src="https://randomuser.me/api/portraits/women/32.jpg" alt="Customer" class="w-12 h-12 rounded-full mr-4">
                        <div>
                            <h4 class="font-bold">Priya Sharma</h4>
                            <div class="flex text-yellow-500">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                            </div>
                        </div>
                    </div>
                    <p class="text-gray-300">"The Mercedes E-Class was perfect for our weekend getaway. The booking process was seamless and the car was in excellent condition."</p>
                </div>
                
                <div class="testimonial-card p-6 rounded-xl">
                    <div class="flex items-center mb-4">
                        <img src="https://randomuser.me/api/portraits/men/45.jpg" alt="Customer" class="w-12 h-12 rounded-full mr-4">
                        <div>
                            <h4 class="font-bold">Rahul Patel</h4>
                            <div class="flex text-yellow-400">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                            </div>
                        </div>
                    </div>
                    <p class="text-gray-300">"I rented the Toyota Fortuner for a family trip. Spacious, comfortable, and the service was excellent. Will definitely use DriveEasy again!"</p>
                </div>
                
                <div class="testimonial-card p-6 rounded-xl">
                    <div class="flex items-center mb-4">
                        <img src="https://randomuser.me/api/portraits/women/68.jpg" alt="Customer" class="w-12 h-12 rounded-full mr-4">
                        <div>
                            <h4 class="font-bold">Ananya Gupta</h4>
                            <div class="flex text-yellow-400">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star-half-alt"></i>
                            </div>
                        </div>
                    </div>
                    <p class="text-gray-300">"Great experience renting the Swift for city commuting. Affordable rates and the pickup/drop process was very convenient."</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Call to Action -->
    <section class="py-16 bg-red-600 text-white">
        <div class="container mx-auto px-4 text-center">
            <h2 class="text-3xl font-bold mb-4">Ready to Hit the Road?</h2>
            <p class="text-xl mb-8 max-w-2xl mx-auto">Book your perfect vehicle today and enjoy a seamless rental experience</p>
            <button class="bg-white text-blue-600 hover:bg-gray-100 px-8 py-3 rounded-md font-bold text-lg transition">
                Book Your Car Now
            </button>
        </div>
    </section>

    <!-- Footer -->
    <footer id="contact" class="bg-gray-800 text-white py-12">
        <div class="container mx-auto px-4">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
                <div>
                    <div class="flex items-center space-x-2 mb-4">
                        <i class="fas fa-car text-red-400 text-2xl"></i>
                        <span class="text-xl font-bold">VIP CAR CLUB</span>
                    </div>
                    <p class="text-gray-400 mb-4">Premium car rental service with the best vehicles and customer experience.</p>
                    <div class="flex space-x-4">
                        <a href="#" class="text-gray-400 hover:text-white">
                            <i class="fab fa-facebook-f"></i>
                        </a>
                        <a href="#" class="text-gray-400 hover:text-white">
                            <i class="fab fa-twitter"></i>
                        </a>
                        <a href="#" class="text-gray-400 hover:text-white">
                            <i class="fab fa-instagram"></i>
                        </a>
                        <a href="#" class="text-gray-400 hover:text-white">
                            <i class="fab fa-linkedin-in"></i>
                        </a>
                    </div>
                </div>
                
                <div>
                    <h3 class="text-lg font-bold mb-4">Quick Links</h3>
                    <ul class="space-y-2">
                        <li><a href="#" class="text-gray-400 hover:text-white">Home</a></li>
                        <li><a href="#vehicles" class="text-gray-400 hover:text-white">Vehicles</a></li>
                        <li><a href="#how-it-works" class="text-gray-400 hover:text-white">How It Works</a></li>
                        <li><a href="#testimonials" class="text-gray-400 hover:text-white">Testimonials</a></li>
                        <li><a href="#contact" class="text-gray-400 hover:text-white">Contact</a></li>
                    </ul>
                </div>
                
                <div>
                    <h3 class="text-lg font-bold mb-4">Contact Us</h3>
                    <ul class="space-y-2">
                        <li class="flex items-center">
                            <i class="fas fa-map-marker-alt mr-2 text-blue-400"></i>
                            <span class="text-gray-400">Baniyawala, Dehradun, Rishikesh</span>
                        </li>
                        <li class="flex items-center">
                            <i class="fas fa-phone-alt mr-2 text-blue-400"></i>
                            <span class="text-gray-400">+91 79068 31558</span>
                        </li>
                        <li class="flex items-center">
                            <i class="fas fa-envelope mr-2 text-blue-400"></i>
                            <span class="text-gray-400">info@vipcarclub.com</span>
                        </li>
                    </ul>
                </div>
                
                <div>
                    <h3 class="text-lg font-bold mb-4">Newsletter</h3>
                    <p class="text-gray-400 mb-4">Subscribe to get updates on special offers</p>
                    <div class="flex">
                        <input type="email" placeholder="Your email" class="bg-gray-700 text-white px-4 py-2 rounded-l-md w-full focus:outline-none">
                        <button class="bg-blue-600 hover:bg-blue-700 px-4 py-2 rounded-r-md">
                            <i class="fas fa-paper-plane"></i>
                        </button>
                    </div>
                </div>
            </div>
            
            <div class="border-t border-gray-700 mt-8 pt-8 text-center text-gray-400">
                <p>&copy; 2023 VIP CAR CLUB. All rights reserved.</p>
            </div>
        </div>
    </footer>

    <!-- Booking Form Modal -->
    <div id="bookingForm" class="hidden fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50">
        <div class="bg-white p-6 rounded-2xl shadow-xl w-96">
            <h2 class="text-xl font-bold mb-4">Book Your Car</h2>
            <form action="" method="POST" class="space-y-4">
                <?php if($_SERVER["REQUEST_METHOD"] == "POST"){ 
                    $name = $_POST['name']; 
                    $email = $_POST['email']; 
                    $phone = $_POST['phone']; 
                    $car = $_POST['car']; 
                    $pickup_date = $_POST['pickup_date']; 
                    $return_date = $_POST['return_date']; 

                    // Email to Business Owner
                    $to = "info@vipcarclub.com";
                    $subject = "New Car Booking Request - $car";
                    $message = "Name: $name \nEmail: $email \nPhone: $phone \nCar: $car \nPickup Date: $pickup_date \nReturn Date: $return_date";
                    $headers = "From: noreply@vipcarclub.com";
                    $ownerMail = mail($to, $subject, $message, $headers);

                    // Auto Confirmation Email to Customer
                    $subject2 = "Booking Request Received - VIP Car Club";
                    $message2 = "Hello $name,\n\nThank you for choosing VIP Car Club 🚗✨\nWe have received your booking request for $car.\nPickup Date: $pickup_date\nReturn Date: $return_date\n\nOur team will contact you shortly.\n\nRegards,\nVIP Car Club Team";
                    $headers2 = "From: info@vipcarclub.com";
                    $customerMail = mail($email, $subject2, $message2, $headers2);

                    // WhatsApp Direct Link
                    $whatsappNumber = "917906831558";
                    $waMessage = "New Booking Request:%0A Name: $name%0A Phone: $phone%0A Car: $car%0A Pickup: $pickup_date%0A Return: $return_date";

                    if($ownerMail && $customerMail){ 
                        echo '<div class="bg-green-100 border border-green-400 text-green-700 px-4 py-3 rounded mb-4">
                            <div class="font-bold">🚗 VIP Car Club Booking Request</div>
                            <div class="mt-2">👤 Name / नाम: '.$name.'</div>
                            <div>📞 Phone / मोबाइल: '.$phone.'</div>
                            <div>🚘 Car / गाड़ी: '.$car.'</div>
                            <div>📅 Pickup Date / लेने की तारीख: '.$pickup_date.'</div>
                            <div>📅 Return Date / लौटाने की तारीख: '.$return_date.'</div>
                            <div class="mt-2">✅ Our team will confirm shortly / हमारी टीम जल्दी ही कन्फ़र्म करेगी।</div>
                        </div>';
                        echo '<a href="https://wa.me/'.$whatsappNumber.'?text='.$waMessage.'" target="_blank" class="w-full bg-green-500 hover:bg-green-600 text-white py-2 rounded-lg flex items-center justify-center mt-4 transition">
                                <i class="fab fa-whatsapp mr-2 text-xl"></i> Message Us on WhatsApp
                              </a>';
                    } else { 
                        echo '<div class="bg-red-100 border border-red-400 text-red-700 px-4 py-3 rounded mb-4">❌ Failed to send booking request. Please try again.</div>';
                    }
                } ?>
                <input type="text" name="name" placeholder="Your Name" required class="w-full p-2 border rounded-lg">
                <input type="email" name="email" placeholder="Your Email" required class="w-full p-2 border rounded-lg">
                <input type="text" name="phone" placeholder="Phone Number" required class="w-full p-2 border rounded-lg">
                <select name="car" required class="w-full p-2 border rounded-lg">
                    <option value="">Select Car</option>
                    <option value="Defender">Land Rover Defender</option>
                    <option value="Fortuner">Toyota Fortuner</option>
                    <option value="Swift">Maruti Swift</option>
                </select>
                <input type="date" name="pickup_date" required class="w-full p-2 border rounded-lg">
                <input type="date" name="return_date" required class="w-full p-2 border rounded-lg">
                <button type="submit" class="w-full bg-blue-600 text-white py-2 rounded-lg hover:bg-blue-700 transition">Send Booking</button>
            </form>
            <button onclick="document.getElementById('bookingForm').classList.add('hidden')" class="mt-4 text-red-500 hover:text-red-700 transition">Cancel</button>
        </div>
    </div>

    <script>
        // Function to open booking form
        function openBookingForm(carName) {
            document.querySelector("select[name='car']").value = carName;
            document.getElementById("bookingForm").classList.remove("hidden");
        }

        // Update all Book Now buttons to use the new modal
        document.querySelectorAll('.book-now').forEach(button => {
            button.addEventListener('click', function(e) {
                e.preventDefault();
                const carName = this.closest('.car-card').querySelector('h3').textContent;
                openBookingForm(carName);
            });
        });

        // Simple animation for vehicle cards when they come into view
        // Animation for vehicle cards when they come into view
        const carCards = document.querySelectorAll('.car-card');
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('fade-in');
                    observer.unobserve(entry.target);
                }
            });
        }, { threshold: 0.1 });
        
        carCards.forEach(card => {
            observer.observe(card);
        });
