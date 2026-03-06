import { useState, useMemo } from "react";

const COLORS = {
  primary: "#2874f0",
  primaryDark: "#1a5dc7",
  accent: "#ff6161",
  yellow: "#ffc200",
  green: "#26a541",
  bg: "#f1f3f6",
  white: "#ffffff",
  text: "#212121",
  muted: "#878787",
  border: "#e0e0e0",
  surface: "#f9f9f9",
};

const PRODUCTS = [
  { id: 1, name: "Samsung Galaxy S24 Ultra", category: "Mobiles", price: 124999, originalPrice: 144999, rating: 4.5, reviews: 12843, image: "📱", badge: "Best Seller", color: "#e3f2fd" },
  { id: 2, name: "Apple iPhone 15 Pro Max", category: "Mobiles", price: 159900, originalPrice: 179900, rating: 4.7, reviews: 8921, image: "📱", badge: "Top Rated", color: "#f3e5f5" },
  { id: 3, name: "OnePlus 12 5G", category: "Mobiles", price: 64999, originalPrice: 74999, rating: 4.4, reviews: 5432, image: "📱", badge: "Trending", color: "#e8f5e9" },
  { id: 4, name: 'Sony Bravia 65" 4K OLED', category: "TVs", price: 189990, originalPrice: 229990, rating: 4.6, reviews: 3201, image: "📺", badge: "Premium", color: "#fff3e0" },
  { id: 5, name: 'LG QNED 55" Smart TV', category: "TVs", price: 79990, originalPrice: 99990, rating: 4.3, reviews: 2876, image: "📺", badge: "Deal", color: "#e1f5fe" },
  { id: 6, name: "Dell XPS 15 Laptop", category: "Laptops", price: 189990, originalPrice: 209990, rating: 4.7, reviews: 4512, image: "💻", badge: "Top Rated", color: "#fce4ec" },
  { id: 7, name: "MacBook Air M3", category: "Laptops", price: 114900, originalPrice: 124900, rating: 4.8, reviews: 9823, image: "💻", badge: "Best Seller", color: "#e8eaf6" },
  { id: 8, name: "HP Pavilion 14 Gaming", category: "Laptops", price: 67990, originalPrice: 79990, rating: 4.2, reviews: 3102, image: "💻", badge: "Hot Deal", color: "#f9fbe7" },
  { id: 9, name: "Sony WH-1000XM5 Headphones", category: "Audio", price: 29990, originalPrice: 34990, rating: 4.8, reviews: 14231, image: "🎧", badge: "Award Winner", color: "#ede7f6" },
  { id: 10, name: "JBL Flip 6 Speaker", category: "Audio", price: 9999, originalPrice: 13999, rating: 4.5, reviews: 7643, image: "🔊", badge: "Popular", color: "#e0f2f1" },
  { id: 11, name: "Nike Air Max 270", category: "Fashion", price: 12995, originalPrice: 15995, rating: 4.4, reviews: 6201, image: "👟", badge: "Trending", color: "#fff8e1" },
  { id: 12, name: "Levi's 511 Slim Jeans", category: "Fashion", price: 2999, originalPrice: 4999, rating: 4.3, reviews: 9102, image: "👖", badge: "40% Off", color: "#e3f2fd" },
  { id: 13, name: "Instant Pot Pro 8Qt", category: "Kitchen", price: 12499, originalPrice: 15999, rating: 4.6, reviews: 4321, image: "🍳", badge: "Best Seller", color: "#fbe9e7" },
  { id: 14, name: "Dyson V15 Vacuum", category: "Appliances", price: 54990, originalPrice: 64990, rating: 4.7, reviews: 2987, image: "🧹", badge: "Premium", color: "#f3e5f5" },
  { id: 15, name: "Canon EOS R50 Camera", category: "Cameras", price: 69990, originalPrice: 79990, rating: 4.6, reviews: 1876, image: "📷", badge: "Hot", color: "#e8f5e9" },
  { id: 16, name: "iPad Pro 12.9\" M4", category: "Tablets", price: 109900, originalPrice: 119900, rating: 4.8, reviews: 6543, image: "📟", badge: "New", color: "#e0f7fa" },
];

const CATEGORIES = ["All", "Mobiles", "TVs", "Laptops", "Audio", "Fashion", "Kitchen", "Appliances", "Cameras", "Tablets"];

const BANNERS = [
  { title: "Big Billion Days", subtitle: "Up to 80% OFF on Electronics", emoji: "⚡", bg: "linear-gradient(135deg, #2874f0 0%, #1a5dc7 100%)", accent: "#ffc200" },
  { title: "Fashion Fiesta", subtitle: "Min 50% off on Top Brands", emoji: "👗", bg: "linear-gradient(135deg, #ff6161 0%, #d63031 100%)", accent: "#fff" },
  { title: "Supermart Sale", subtitle: "Groceries at Lowest Prices", emoji: "🛒", bg: "linear-gradient(135deg, #26a541 0%, #1e7e34 100%)", accent: "#ffc200" },
];

function StarRating({ rating }) {
  return (
    <div style={{ display: "flex", alignItems: "center", gap: 3 }}>
      <span style={{
        background: rating >= 4 ? COLORS.green : rating >= 3 ? "#ff9f00" : COLORS.accent,
        color: "#fff", fontSize: 11, fontWeight: 700,
        padding: "2px 6px", borderRadius: 3,
        display: "flex", alignItems: "center", gap: 2,
      }}>
        {rating} ★
      </span>
    </div>
  );
}

function ProductCard({ product, onAddToCart, onAddToWishlist, wishlist, onViewProduct }) {
  const discount = Math.round((1 - product.price / product.originalPrice) * 100);
  const isWishlisted = wishlist.includes(product.id);
  const [hover, setHover] = useState(false);

  return (
    <div
      onMouseEnter={() => setHover(true)}
      onMouseLeave={() => setHover(false)}
      onClick={() => onViewProduct(product)}
      style={{
        background: COLORS.white, borderRadius: 4,
        border: `1px solid ${hover ? COLORS.primary : COLORS.border}`,
        overflow: "hidden", cursor: "pointer", position: "relative",
        transition: "all 0.2s ease",
        boxShadow: hover ? "0 4px 20px rgba(40,116,240,0.15)" : "0 1px 4px rgba(0,0,0,0.08)",
        transform: hover ? "translateY(-2px)" : "none",
      }}
    >
      {/* Badge */}
      {product.badge && (
        <div style={{
          position: "absolute", top: 8, left: 8, zIndex: 2,
          background: COLORS.accent, color: "#fff",
          fontSize: 10, fontWeight: 700, padding: "2px 7px", borderRadius: 2,
        }}>{product.badge}</div>
      )}

      {/* Wishlist */}
      <button
        onClick={e => { e.stopPropagation(); onAddToWishlist(product.id); }}
        style={{
          position: "absolute", top: 8, right: 8, zIndex: 2,
          background: "rgba(255,255,255,0.9)", border: "none",
          borderRadius: "50%", width: 30, height: 30,
          display: "flex", alignItems: "center", justifyContent: "center",
          cursor: "pointer", fontSize: 15,
          boxShadow: "0 1px 4px rgba(0,0,0,0.15)",
          color: isWishlisted ? "#ff6161" : "#ccc",
        }}
      >♥</button>

      {/* Image area */}
      <div style={{
        background: product.color, height: 180,
        display: "flex", alignItems: "center", justifyContent: "center",
        fontSize: 72,
      }}>{product.image}</div>

      {/* Info */}
      <div style={{ padding: "12px 14px 14px" }}>
        <div style={{ fontSize: 13, fontWeight: 600, color: COLORS.text, marginBottom: 4, lineHeight: 1.4,
          overflow: "hidden", display: "-webkit-box", WebkitLineClamp: 2, WebkitBoxOrient: "vertical" }}>
          {product.name}
        </div>
        <div style={{ fontSize: 11, color: COLORS.muted, marginBottom: 6 }}>{product.category}</div>
        <StarRating rating={product.rating} />
        <div style={{ fontSize: 10, color: COLORS.muted, marginTop: 2 }}>({product.reviews.toLocaleString()} reviews)</div>

        <div style={{ marginTop: 8, display: "flex", alignItems: "baseline", gap: 6, flexWrap: "wrap" }}>
          <span style={{ fontSize: 16, fontWeight: 700, color: COLORS.text }}>
            ₹{product.price.toLocaleString()}
          </span>
          <span style={{ fontSize: 12, color: COLORS.muted, textDecoration: "line-through" }}>
            ₹{product.originalPrice.toLocaleString()}
          </span>
          <span style={{ fontSize: 12, fontWeight: 700, color: COLORS.green }}>{discount}% off</span>
        </div>

        <button
          onClick={e => { e.stopPropagation(); onAddToCart(product); }}
          style={{
            marginTop: 10, width: "100%",
            background: hover ? COLORS.primary : "transparent",
            color: hover ? "#fff" : COLORS.primary,
            border: `1.5px solid ${COLORS.primary}`,
            borderRadius: 3, padding: "7px 0",
            fontSize: 12, fontWeight: 700, cursor: "pointer",
            transition: "all 0.2s",
          }}
        >🛒 Add to Cart</button>
      </div>
    </div>
  );
}

function CartDrawer({ cart, onClose, onRemove, onUpdateQty, onCheckout }) {
  const total = cart.reduce((s, i) => s + i.price * i.qty, 0);
  const savings = cart.reduce((s, i) => s + (i.originalPrice - i.price) * i.qty, 0);

  return (
    <div style={{
      position: "fixed", inset: 0, zIndex: 1000,
      display: "flex", justifyContent: "flex-end",
    }}>
      <div onClick={onClose} style={{ flex: 1, background: "rgba(0,0,0,0.5)" }} />
      <div style={{
        width: 400, background: COLORS.white, display: "flex", flexDirection: "column",
        boxShadow: "-4px 0 24px rgba(0,0,0,0.2)",
        animation: "slideLeft 0.25s ease",
      }}>
        {/* Header */}
        <div style={{ background: COLORS.primary, padding: "16px 20px", display: "flex", justifyContent: "space-between", alignItems: "center" }}>
          <span style={{ color: "#fff", fontWeight: 700, fontSize: 16 }}>🛒 My Cart ({cart.length})</span>
          <button onClick={onClose} style={{ background: "none", border: "none", color: "#fff", fontSize: 20, cursor: "pointer" }}>✕</button>
        </div>

        {/* Items */}
        <div style={{ flex: 1, overflowY: "auto", padding: 16 }}>
          {cart.length === 0 ? (
            <div style={{ textAlign: "center", padding: "60px 20px", color: COLORS.muted }}>
              <div style={{ fontSize: 60, marginBottom: 16 }}>🛒</div>
              <div style={{ fontSize: 16, fontWeight: 600, marginBottom: 8 }}>Your cart is empty</div>
              <div style={{ fontSize: 13 }}>Add items to get started</div>
            </div>
          ) : cart.map(item => (
            <div key={item.id} style={{
              display: "flex", gap: 12, padding: "12px 0",
              borderBottom: `1px solid ${COLORS.border}`,
            }}>
              <div style={{
                background: item.color, width: 70, height: 70, borderRadius: 4,
                display: "flex", alignItems: "center", justifyContent: "center",
                fontSize: 32, flexShrink: 0,
              }}>{item.image}</div>
              <div style={{ flex: 1, minWidth: 0 }}>
                <div style={{ fontSize: 13, fontWeight: 600, color: COLORS.text, lineHeight: 1.4, marginBottom: 4,
                  overflow: "hidden", whiteSpace: "nowrap", textOverflow: "ellipsis" }}>{item.name}</div>
                <div style={{ fontSize: 14, fontWeight: 700, color: COLORS.text }}>₹{item.price.toLocaleString()}</div>
                <div style={{ display: "flex", alignItems: "center", gap: 8, marginTop: 6 }}>
                  <button onClick={() => onUpdateQty(item.id, -1)} style={{
                    width: 24, height: 24, border: `1px solid ${COLORS.border}`, borderRadius: 2,
                    background: "#f5f5f5", cursor: "pointer", fontWeight: 700, fontSize: 14,
                  }}>−</button>
                  <span style={{ fontSize: 13, fontWeight: 600, minWidth: 20, textAlign: "center" }}>{item.qty}</span>
                  <button onClick={() => onUpdateQty(item.id, 1)} style={{
                    width: 24, height: 24, border: `1px solid ${COLORS.border}`, borderRadius: 2,
                    background: "#f5f5f5", cursor: "pointer", fontWeight: 700, fontSize: 14,
                  }}>+</button>
                  <button onClick={() => onRemove(item.id)} style={{
                    marginLeft: "auto", background: "none", border: "none",
                    color: COLORS.accent, cursor: "pointer", fontSize: 12, fontWeight: 600,
                  }}>Remove</button>
                </div>
              </div>
            </div>
          ))}
        </div>

        {/* Footer */}
        {cart.length > 0 && (
          <div style={{ padding: 16, borderTop: `1px solid ${COLORS.border}` }}>
            {savings > 0 && (
              <div style={{ background: "#e8f5e9", borderRadius: 3, padding: "8px 12px", marginBottom: 12,
                fontSize: 13, color: COLORS.green, fontWeight: 600 }}>
                🎉 You're saving ₹{savings.toLocaleString()} on this order!
              </div>
            )}
            <div style={{ display: "flex", justifyContent: "space-between", marginBottom: 4 }}>
              <span style={{ fontSize: 13, color: COLORS.muted }}>Subtotal</span>
              <span style={{ fontSize: 13, fontWeight: 600 }}>₹{total.toLocaleString()}</span>
            </div>
            <div style={{ display: "flex", justifyContent: "space-between", marginBottom: 12 }}>
              <span style={{ fontSize: 13, color: COLORS.muted }}>Delivery</span>
              <span style={{ fontSize: 13, fontWeight: 600, color: COLORS.green }}>FREE</span>
            </div>
            <div style={{ display: "flex", justifyContent: "space-between", marginBottom: 16,
              paddingTop: 10, borderTop: `1px solid ${COLORS.border}` }}>
              <span style={{ fontSize: 15, fontWeight: 700 }}>Total</span>
              <span style={{ fontSize: 18, fontWeight: 800, color: COLORS.primary }}>₹{total.toLocaleString()}</span>
            </div>
            <button onClick={onCheckout} style={{
              width: "100%", background: COLORS.accent, color: "#fff",
              border: "none", borderRadius: 3, padding: "14px 0",
              fontSize: 15, fontWeight: 800, cursor: "pointer",
              letterSpacing: 0.5,
            }}>Place Order →</button>
          </div>
        )}
      </div>
    </div>
  );
}

function ProductModal({ product, onClose, onAddToCart, onAddToWishlist, wishlist }) {
  const discount = Math.round((1 - product.price / product.originalPrice) * 100);
  const isWishlisted = wishlist.includes(product.id);

  return (
    <div style={{ position: "fixed", inset: 0, zIndex: 1000, display: "flex", alignItems: "center", justifyContent: "center" }}>
      <div onClick={onClose} style={{ position: "absolute", inset: 0, background: "rgba(0,0,0,0.6)" }} />
      <div style={{
        position: "relative", background: COLORS.white, borderRadius: 6,
        width: "min(700px, 95vw)", maxHeight: "90vh", overflowY: "auto",
        boxShadow: "0 20px 60px rgba(0,0,0,0.3)",
        animation: "popIn 0.2s ease",
      }}>
        <button onClick={onClose} style={{
          position: "absolute", top: 12, right: 12, zIndex: 1,
          background: "#f5f5f5", border: "none", borderRadius: "50%",
          width: 32, height: 32, cursor: "pointer", fontSize: 14, fontWeight: 700,
        }}>✕</button>

        <div style={{ display: "flex", flexDirection: "row", flexWrap: "wrap" }}>
          {/* Left: image */}
          <div style={{
            background: product.color, width: "min(280px, 100%)", minHeight: 280,
            display: "flex", alignItems: "center", justifyContent: "center",
            fontSize: 100, padding: 24,
          }}>{product.image}</div>

          {/* Right: details */}
          <div style={{ flex: 1, minWidth: 240, padding: 28 }}>
            <div style={{ fontSize: 10, color: COLORS.muted, fontWeight: 600, textTransform: "uppercase",
              letterSpacing: 1, marginBottom: 6 }}>{product.category}</div>
            <h2 style={{ fontSize: 20, fontWeight: 700, color: COLORS.text, marginBottom: 12, lineHeight: 1.4 }}>{product.name}</h2>

            <div style={{ display: "flex", alignItems: "center", gap: 8, marginBottom: 16 }}>
              <StarRating rating={product.rating} />
              <span style={{ fontSize: 12, color: COLORS.muted }}>{product.reviews.toLocaleString()} Ratings & Reviews</span>
            </div>

            <div style={{ display: "flex", alignItems: "baseline", gap: 10, marginBottom: 6 }}>
              <span style={{ fontSize: 28, fontWeight: 800, color: COLORS.text }}>₹{product.price.toLocaleString()}</span>
              <span style={{ fontSize: 15, color: COLORS.muted, textDecoration: "line-through" }}>₹{product.originalPrice.toLocaleString()}</span>
              <span style={{ fontSize: 15, fontWeight: 700, color: COLORS.green }}>{discount}% off</span>
            </div>

            <div style={{ background: "#e8f5e9", borderRadius: 3, padding: "8px 12px", marginBottom: 20,
              fontSize: 13, color: COLORS.green, fontWeight: 600 }}>
              🎉 Save ₹{(product.originalPrice - product.price).toLocaleString()} on this product!
            </div>

            {/* Features */}
            <div style={{ marginBottom: 20 }}>
              {["Free Delivery", "10 Days Replacement", "1 Year Warranty", "Secure Payment"].map(f => (
                <div key={f} style={{ display: "flex", alignItems: "center", gap: 8, marginBottom: 8, fontSize: 13, color: COLORS.text }}>
                  <span style={{ color: COLORS.green, fontWeight: 700 }}>✓</span> {f}
                </div>
              ))}
            </div>

            <div style={{ display: "flex", gap: 10 }}>
              <button onClick={() => { onAddToCart(product); onClose(); }} style={{
                flex: 1, background: COLORS.yellow, border: "none", borderRadius: 3,
                padding: "13px 0", fontSize: 14, fontWeight: 800, cursor: "pointer",
                color: COLORS.text,
              }}>🛒 Add to Cart</button>
              <button onClick={() => onAddToWishlist(product.id)} style={{
                width: 46, background: isWishlisted ? "#ffe0e0" : "#f5f5f5",
                border: `1.5px solid ${isWishlisted ? COLORS.accent : COLORS.border}`,
                borderRadius: 3, cursor: "pointer", fontSize: 18,
                color: isWishlisted ? COLORS.accent : COLORS.muted,
              }}>♥</button>
            </div>
          </div>
        </div>
      </div>
    </div>
  );
}

function Toast({ message, onDone }) {
  useState(() => { setTimeout(onDone, 2500); });
  return (
    <div style={{
      position: "fixed", bottom: 24, left: "50%", transform: "translateX(-50%)",
      background: "#323232", color: "#fff", padding: "12px 24px", borderRadius: 4,
      fontSize: 13, fontWeight: 600, zIndex: 2000,
      boxShadow: "0 4px 16px rgba(0,0,0,0.3)",
      animation: "fadeUp 0.2s ease",
    }}>{message}</div>
  );
}

export default function ShopKart() {
  const [cart, setCart] = useState([]);
  const [wishlist, setWishlist] = useState([]);
  const [search, setSearch] = useState("");
  const [category, setCategory] = useState("All");
  const [sortBy, setSortBy] = useState("default");
  const [cartOpen, setCartOpen] = useState(false);
  const [viewProduct, setViewProduct] = useState(null);
  const [toast, setToast] = useState(null);
  const [banner, setBanner] = useState(0);
  const [page, setPage] = useState("home"); // home | wishlist | orders
  const [orders, setOrders] = useState([]);
  const [priceRange, setPriceRange] = useState([0, 250000]);

  const showToast = msg => setToast(msg);

  const addToCart = product => {
    setCart(prev => {
      const ex = prev.find(i => i.id === product.id);
      if (ex) return prev.map(i => i.id === product.id ? { ...i, qty: i.qty + 1 } : i);
      return [...prev, { ...product, qty: 1 }];
    });
    showToast(`✓ "${product.name}" added to cart!`);
  };

  const removeFromCart = id => setCart(prev => prev.filter(i => i.id !== id));

  const updateQty = (id, delta) => setCart(prev =>
    prev.map(i => i.id === id ? { ...i, qty: Math.max(1, i.qty + delta) } : i)
  );

  const toggleWishlist = id => {
    setWishlist(prev =>
      prev.includes(id) ? prev.filter(x => x !== id) : [...prev, id]
    );
    const p = PRODUCTS.find(p => p.id === id);
    showToast(wishlist.includes(id) ? `Removed from wishlist` : `♥ Added to wishlist!`);
  };

  const checkout = () => {
    const newOrder = {
      id: Date.now(),
      items: [...cart],
      total: cart.reduce((s, i) => s + i.price * i.qty, 0),
      date: new Date().toLocaleDateString("en-IN", { day: "numeric", month: "short", year: "numeric" }),
      status: "Confirmed",
    };
    setOrders(prev => [newOrder, ...prev]);
    setCart([]);
    setCartOpen(false);
    showToast("🎉 Order placed successfully!");
    setPage("orders");
  };

  const filtered = useMemo(() => {
    let list = PRODUCTS.filter(p => {
      const matchCat = category === "All" || p.category === category;
      const matchSearch = p.name.toLowerCase().includes(search.toLowerCase()) || p.category.toLowerCase().includes(search.toLowerCase());
      const matchPrice = p.price >= priceRange[0] && p.price <= priceRange[1];
      return matchCat && matchSearch && matchPrice;
    });
    if (sortBy === "price-asc") list = [...list].sort((a, b) => a.price - b.price);
    if (sortBy === "price-desc") list = [...list].sort((a, b) => b.price - a.price);
    if (sortBy === "rating") list = [...list].sort((a, b) => b.rating - a.rating);
    if (sortBy === "discount") list = [...list].sort((a, b) => (b.originalPrice - b.price) / b.originalPrice - (a.originalPrice - a.price) / a.originalPrice);
    return list;
  }, [search, category, sortBy, priceRange]);

  const wishlistProducts = PRODUCTS.filter(p => wishlist.includes(p.id));
  const cartCount = cart.reduce((s, i) => s + i.qty, 0);

  return (
    <div style={{ fontFamily: "'Segoe UI', system-ui, sans-serif", background: COLORS.bg, minHeight: "100vh" }}>
      <style>{`
        @keyframes slideLeft { from { transform: translateX(100%); } to { transform: translateX(0); } }
        @keyframes popIn { from { opacity: 0; transform: scale(0.93); } to { opacity: 1; transform: scale(1); } }
        @keyframes fadeUp { from { opacity: 0; transform: translateY(10px) translateX(-50%); } to { opacity: 1; transform: translateY(0) translateX(-50%); } }
        * { box-sizing: border-box; }
        button { font-family: inherit; }
        input { font-family: inherit; }
        select { font-family: inherit; }
        ::-webkit-scrollbar { width: 6px; height: 6px; }
        ::-webkit-scrollbar-track { background: #f1f1f1; }
        ::-webkit-scrollbar-thumb { background: #bbb; border-radius: 4px; }
      `}</style>

      {/* NAVBAR */}
      <nav style={{
        background: COLORS.primary, position: "sticky", top: 0, zIndex: 500,
        boxShadow: "0 2px 8px rgba(0,0,0,0.2)",
      }}>
        <div style={{ maxWidth: 1280, margin: "0 auto", padding: "0 16px", display: "flex", alignItems: "center", gap: 16, height: 56 }}>
          {/* Logo */}
          <div
            onClick={() => setPage("home")}
            style={{ cursor: "pointer", flexShrink: 0 }}
          >
            <div style={{ color: "#fff", fontWeight: 900, fontSize: 22, letterSpacing: -0.5, lineHeight: 1 }}>
              Shop<span style={{ color: COLORS.yellow }}>Kart</span>
            </div>
            <div style={{ color: "rgba(255,255,255,0.7)", fontSize: 9, fontStyle: "italic" }}>Explore Plus ✦</div>
          </div>

          {/* Search */}
          <div style={{ flex: 1, position: "relative", maxWidth: 560 }}>
            <input
              value={search}
              onChange={e => { setSearch(e.target.value); setPage("home"); }}
              placeholder="Search for products, brands and more"
              style={{
                width: "100%", padding: "9px 44px 9px 16px",
                border: "none", borderRadius: 2, fontSize: 14,
                outline: "none", background: "#fff",
              }}
            />
            <span style={{
              position: "absolute", right: 0, top: 0, bottom: 0,
              background: COLORS.yellow, width: 44,
              display: "flex", alignItems: "center", justifyContent: "center",
              borderRadius: "0 2px 2px 0", fontSize: 18, cursor: "pointer",
            }}>🔍</span>
          </div>

          {/* Nav actions */}
          <div style={{ display: "flex", gap: 8, marginLeft: "auto", flexShrink: 0 }}>
            {[
              { label: "Home", icon: "🏠", action: () => setPage("home"), active: page === "home" },
              { label: `Wishlist${wishlist.length ? ` (${wishlist.length})` : ""}`, icon: "♥", action: () => setPage("wishlist"), active: page === "wishlist" },
              { label: `Orders`, icon: "📦", action: () => setPage("orders"), active: page === "orders" },
            ].map(btn => (
              <button key={btn.label} onClick={btn.action} style={{
                background: btn.active ? "rgba(255,255,255,0.2)" : "transparent",
                border: "none", color: "#fff", padding: "6px 10px", borderRadius: 2,
                cursor: "pointer", fontSize: 12, fontWeight: 600, display: "flex",
                flexDirection: "column", alignItems: "center", gap: 1,
                transition: "background 0.15s",
              }}>
                <span style={{ fontSize: 16 }}>{btn.icon}</span>
                <span>{btn.label}</span>
              </button>
            ))}

            <button onClick={() => setCartOpen(true)} style={{
              background: "transparent", border: "none", color: "#fff",
              padding: "6px 10px", borderRadius: 2, cursor: "pointer",
              fontSize: 12, fontWeight: 600, display: "flex", flexDirection: "column", alignItems: "center", gap: 1,
              position: "relative",
            }}>
              <span style={{ fontSize: 16 }}>🛒</span>
              <span>Cart</span>
              {cartCount > 0 && (
                <span style={{
                  position: "absolute", top: 0, right: 2,
                  background: COLORS.accent, color: "#fff",
                  width: 18, height: 18, borderRadius: "50%",
                  fontSize: 10, fontWeight: 800,
                  display: "flex", alignItems: "center", justifyContent: "center",
                }}>{cartCount}</span>
              )}
            </button>
          </div>
        </div>
      </nav>

      {/* HOME PAGE */}
      {page === "home" && (
        <div style={{ maxWidth: 1280, margin: "0 auto", padding: "0 16px" }}>

          {/* Banner Carousel */}
          {!search && (
            <div style={{ margin: "16px 0", position: "relative", borderRadius: 6, overflow: "hidden" }}>
              <div style={{
                background: BANNERS[banner].bg, padding: "40px 48px",
                display: "flex", alignItems: "center", justifyContent: "space-between",
                minHeight: 180,
              }}>
                <div>
                  <div style={{ color: BANNERS[banner].accent, fontSize: 13, fontWeight: 700, letterSpacing: 2, textTransform: "uppercase", marginBottom: 8 }}>
                    Limited Time Offer
                  </div>
                  <div style={{ color: "#fff", fontSize: 36, fontWeight: 900, lineHeight: 1.1 }}>{BANNERS[banner].title}</div>
                  <div style={{ color: "rgba(255,255,255,0.8)", fontSize: 16, marginTop: 8 }}>{BANNERS[banner].subtitle}</div>
                  <button style={{
                    marginTop: 20, background: BANNERS[banner].accent, color: banner === 0 ? "#000" : COLORS.primary,
                    border: "none", borderRadius: 3, padding: "10px 24px", fontSize: 13, fontWeight: 800, cursor: "pointer",
                  }}>Shop Now →</button>
                </div>
                <div style={{ fontSize: 100, opacity: 0.9 }}>{BANNERS[banner].emoji}</div>
              </div>
              <div style={{ display: "flex", gap: 6, justifyContent: "center", padding: "10px 0", background: "rgba(0,0,0,0.05)" }}>
                {BANNERS.map((_, i) => (
                  <button key={i} onClick={() => setBanner(i)} style={{
                    width: i === banner ? 24 : 8, height: 8,
                    borderRadius: 4, border: "none",
                    background: i === banner ? COLORS.primary : "#ccc",
                    cursor: "pointer", transition: "all 0.2s", padding: 0,
                  }} />
                ))}
              </div>
            </div>
          )}

          {/* Category pills */}
          {!search && (
            <div style={{ display: "flex", gap: 8, overflowX: "auto", padding: "4px 0 12px", marginBottom: 4 }}>
              {CATEGORIES.map(cat => (
                <button key={cat} onClick={() => setCategory(cat)} style={{
                  background: category === cat ? COLORS.primary : COLORS.white,
                  color: category === cat ? "#fff" : COLORS.text,
                  border: `1px solid ${category === cat ? COLORS.primary : COLORS.border}`,
                  borderRadius: 20, padding: "6px 16px", fontSize: 13, fontWeight: 600,
                  cursor: "pointer", whiteSpace: "nowrap", flexShrink: 0,
                  transition: "all 0.15s",
                }}>{cat}</button>
              ))}
            </div>
          )}

          {/* Filters row */}
          <div style={{
            display: "flex", alignItems: "center", gap: 12, marginBottom: 16,
            background: COLORS.white, padding: "10px 16px", borderRadius: 4,
            border: `1px solid ${COLORS.border}`, flexWrap: "wrap",
          }}>
            <span style={{ fontSize: 13, fontWeight: 700, color: COLORS.text }}>
              {filtered.length} results {search && `for "${search}"`}
            </span>
            <div style={{ marginLeft: "auto", display: "flex", gap: 10, flexWrap: "wrap", alignItems: "center" }}>
              <label style={{ fontSize: 12, color: COLORS.muted, fontWeight: 600 }}>Sort:</label>
              <select value={sortBy} onChange={e => setSortBy(e.target.value)} style={{
                padding: "5px 10px", border: `1px solid ${COLORS.border}`, borderRadius: 3,
                fontSize: 13, cursor: "pointer", outline: "none",
              }}>
                <option value="default">Relevance</option>
                <option value="price-asc">Price: Low to High</option>
                <option value="price-desc">Price: High to Low</option>
                <option value="rating">Best Rating</option>
                <option value="discount">Biggest Discount</option>
              </select>
            </div>
          </div>

          {/* Products grid */}
          {filtered.length === 0 ? (
            <div style={{ textAlign: "center", padding: "80px 20px", color: COLORS.muted }}>
              <div style={{ fontSize: 64, marginBottom: 16 }}>🔍</div>
              <div style={{ fontSize: 18, fontWeight: 700, marginBottom: 8, color: COLORS.text }}>No products found</div>
              <div style={{ fontSize: 14 }}>Try a different search or category</div>
            </div>
          ) : (
            <div style={{
              display: "grid",
              gridTemplateColumns: "repeat(auto-fill, minmax(220px, 1fr))",
              gap: 12, paddingBottom: 40,
            }}>
              {filtered.map(p => (
                <ProductCard key={p.id} product={p}
                  onAddToCart={addToCart}
                  onAddToWishlist={toggleWishlist}
                  wishlist={wishlist}
                  onViewProduct={setViewProduct}
                />
              ))}
            </div>
          )}
        </div>
      )}

      {/* WISHLIST PAGE */}
      {page === "wishlist" && (
        <div style={{ maxWidth: 1280, margin: "0 auto", padding: "24px 16px" }}>
          <h2 style={{ fontSize: 20, fontWeight: 800, color: COLORS.text, marginBottom: 20 }}>
            ♥ My Wishlist ({wishlistProducts.length})
          </h2>
          {wishlistProducts.length === 0 ? (
            <div style={{ textAlign: "center", padding: "80px 20px", color: COLORS.muted }}>
              <div style={{ fontSize: 64, marginBottom: 16 }}>♥</div>
              <div style={{ fontSize: 18, fontWeight: 700, marginBottom: 8, color: COLORS.text }}>Your wishlist is empty</div>
              <div style={{ fontSize: 14, marginBottom: 20 }}>Save items you love to buy them later</div>
              <button onClick={() => setPage("home")} style={{
                background: COLORS.primary, color: "#fff", border: "none",
                borderRadius: 3, padding: "12px 28px", fontSize: 14, fontWeight: 700, cursor: "pointer",
              }}>Continue Shopping</button>
            </div>
          ) : (
            <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fill, minmax(220px, 1fr))", gap: 12 }}>
              {wishlistProducts.map(p => (
                <ProductCard key={p.id} product={p}
                  onAddToCart={addToCart}
                  onAddToWishlist={toggleWishlist}
                  wishlist={wishlist}
                  onViewProduct={setViewProduct}
                />
              ))}
            </div>
          )}
        </div>
      )}

      {/* ORDERS PAGE */}
      {page === "orders" && (
        <div style={{ maxWidth: 900, margin: "0 auto", padding: "24px 16px" }}>
          <h2 style={{ fontSize: 20, fontWeight: 800, color: COLORS.text, marginBottom: 20 }}>📦 My Orders</h2>
          {orders.length === 0 ? (
            <div style={{ textAlign: "center", padding: "80px 20px", color: COLORS.muted }}>
              <div style={{ fontSize: 64, marginBottom: 16 }}>📦</div>
              <div style={{ fontSize: 18, fontWeight: 700, marginBottom: 8, color: COLORS.text }}>No orders yet</div>
              <div style={{ fontSize: 14, marginBottom: 20 }}>Browse products and place your first order!</div>
              <button onClick={() => setPage("home")} style={{
                background: COLORS.primary, color: "#fff", border: "none",
                borderRadius: 3, padding: "12px 28px", fontSize: 14, fontWeight: 700, cursor: "pointer",
              }}>Shop Now</button>
            </div>
          ) : orders.map(order => (
            <div key={order.id} style={{
              background: COLORS.white, border: `1px solid ${COLORS.border}`,
              borderRadius: 4, marginBottom: 16, overflow: "hidden",
            }}>
              <div style={{
                background: "#f5f5f5", padding: "12px 20px",
                display: "flex", justifyContent: "space-between", alignItems: "center",
                borderBottom: `1px solid ${COLORS.border}`, flexWrap: "wrap", gap: 8,
              }}>
                <div>
                  <span style={{ fontSize: 12, color: COLORS.muted }}>ORDER ID: </span>
                  <span style={{ fontSize: 12, fontWeight: 700 }}>#{order.id}</span>
                </div>
                <div style={{ fontSize: 12, color: COLORS.muted }}>Ordered on {order.date}</div>
                <div style={{
                  background: "#e8f5e9", color: COLORS.green, fontWeight: 700,
                  fontSize: 12, padding: "3px 10px", borderRadius: 3,
                }}>✓ {order.status}</div>
                <div style={{ fontWeight: 800, fontSize: 15, color: COLORS.primary }}>₹{order.total.toLocaleString()}</div>
              </div>
              {order.items.map(item => (
                <div key={item.id} style={{
                  display: "flex", alignItems: "center", gap: 14,
                  padding: "14px 20px", borderBottom: `1px solid ${COLORS.border}`,
                }}>
                  <div style={{
                    background: item.color, width: 60, height: 60, borderRadius: 4,
                    display: "flex", alignItems: "center", justifyContent: "center",
                    fontSize: 28, flexShrink: 0,
                  }}>{item.image}</div>
                  <div style={{ flex: 1 }}>
                    <div style={{ fontSize: 14, fontWeight: 600, color: COLORS.text }}>{item.name}</div>
                    <div style={{ fontSize: 13, color: COLORS.muted, marginTop: 2 }}>Qty: {item.qty} × ₹{item.price.toLocaleString()}</div>
                  </div>
                  <div style={{
                    fontSize: 12, color: COLORS.green, fontWeight: 700,
                    background: "#e8f5e9", padding: "4px 10px", borderRadius: 3,
                  }}>Delivered</div>
                </div>
              ))}
            </div>
          ))}
        </div>
      )}

      {/* Cart Drawer */}
      {cartOpen && (
        <CartDrawer
          cart={cart}
          onClose={() => setCartOpen(false)}
          onRemove={removeFromCart}
          onUpdateQty={updateQty}
          onCheckout={checkout}
        />
      )}

      {/* Product Modal */}
      {viewProduct && (
        <ProductModal
          product={viewProduct}
          onClose={() => setViewProduct(null)}
          onAddToCart={addToCart}
          onAddToWishlist={toggleWishlist}
          wishlist={wishlist}
        />
      )}

      {/* Toast */}
      {toast && <Toast message={toast} onDone={() => setToast(null)} />}

      {/* Footer */}
      <footer style={{
        background: "#172337", color: "#fff", padding: "32px 24px",
        marginTop: 40,
      }}>
        <div style={{ maxWidth: 1280, margin: "0 auto" }}>
          <div style={{ display: "flex", gap: 40, flexWrap: "wrap", marginBottom: 24 }}>
            {[
              { title: "About", links: ["About Us", "Careers", "Press", "Blog"] },
              { title: "Help", links: ["Payments", "Shipping", "Returns", "FAQ"] },
              { title: "Policy", links: ["Privacy", "Terms", "Security", "Sitemap"] },
              { title: "Social", links: ["Facebook", "Twitter", "Instagram", "YouTube"] },
            ].map(col => (
              <div key={col.title} style={{ minWidth: 120 }}>
                <div style={{ fontSize: 11, fontWeight: 700, color: "#999", letterSpacing: 1, textTransform: "uppercase", marginBottom: 12 }}>{col.title}</div>
                {col.links.map(l => (
                  <div key={l} style={{ fontSize: 13, color: "#fff", marginBottom: 8, cursor: "pointer", opacity: 0.8 }}>{l}</div>
                ))}
              </div>
            ))}
          </div>
          <div style={{ borderTop: "1px solid rgba(255,255,255,0.1)", paddingTop: 16, display: "flex", justifyContent: "space-between", flexWrap: "wrap", gap: 8 }}>
            <span style={{ fontSize: 13, color: "#999" }}>© 2026 ShopKart. All rights reserved.</span>
            <span style={{ fontSize: 13, color: "#999" }}>Made with ❤️ in India</span>
          </div>
        </div>
      </footer>
    </div>
  );
}