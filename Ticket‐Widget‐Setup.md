# Ticket Widget Setup

The **Ticket Widget** allows you to sell event tickets directly from your website.

---

## 🔧 Installation

```html
<div id="demfati-ticket"></div>
<script src="https://cdn.demfati.com/widgets/ticket.js"></script>
<script>
  dmfwl.init({
    eventId: "EVENT123",
    theme: "dark",
    onPurchase: function(order) {
      console.log("Ticket purchased:", order);
    }
  });
</script>
