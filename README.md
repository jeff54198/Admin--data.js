// ===============================
// WEBSITE UPDATE SYSTEM
// ===============================

// Render cars on page
function renderCars() {
  const container = document.getElementById("car-list");
  if (!container) return;

  container.innerHTML = "";

  cars.forEach(car => {
    container.innerHTML += `
      <div class="car-card">
        <img src="${car.image}" />
        <h3>${car.name}</h3>
        <p>${car.description}</p>
        <strong>$${car.price}</strong>
        <button onclick="contactSeller('${car.name}')">
          Contact Seller
        </button>

        <button onclick="deleteCar(${car.id})">
          Delete (Admin)
        </button>
      </div>
    `;
  });
}

// Contact system
function contactSeller(carName) {
  window.location.href =
    "mailto:Robertjeff521@gmail.com?subject=Interest in " + carName;
}

// Load cars on start
window.onload = renderCars;
