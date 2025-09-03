<?php
// Task 1: Basic Product List (Indexed Array)
$productNames = ["Wireless Mouse", "Mechanical Keyboard", "USB-C Hub", "Portable Speaker"];
$productPrices = [25.99, 79.99, 34.50, 49.99];

echo "Product Names: " . implode(", ", $productNames) . PHP_EOL;
echo "First product price: ₱" . number_format($productPrices[0], 2) . PHP_EOL;
echo "Last product price: ₱" . number_format($productPrices[count($productPrices) - 1], 2) . PHP_EOL;

echo PHP_EOL;

// Task 2: Detailed Product View (Associative Array)
$selectedProduct = [
    "name" => "Mechanical Keyboard",
    "price" => 79.99,
    "brand" => "KeyTech",
    "inStock" => true,
    "description" => "A durable mechanical keyboard with RGB lighting."
];

// Add new key: warranty
$selectedProduct["warranty"] = "2 years";

// Display product details
echo "Product: " . $selectedProduct["name"] . PHP_EOL;
echo "Brand: " . $selectedProduct["brand"] . PHP_EOL;
echo "Price: ₱" . number_format($selectedProduct["price"], 2) . PHP_EOL;
echo "In Stock: " . ($selectedProduct["inStock"] ? "Yes" : "No") . PHP_EOL;
echo "Warranty: " . $selectedProduct["warranty"] . PHP_EOL;

echo PHP_EOL;

// Task 3: Full Catalog (Multidimensional Array)
$catalog = [
    [
        "id" => 1,
        "name" => "Wireless Mouse",
        "price" => 25.99,
        "inStock" => true
    ],
    [
        "id" => 2,
        "name" => "Mechanical Keyboard",
        "price" => 79.99,
        "inStock" => true
    ],
    [
        "id" => 3,
        "name" => "USB-C Hub",
        "price" => 34.50,
        "inStock" => false
    ],
    [
        "id" => 4,
        "name" => "Portable Speaker",
        "price" => 49.99,
        "inStock" => true
    ]
];

echo "--- Full Catalog ---" . PHP_EOL;

foreach ($catalog as $product) {
    echo "Product: " . $product["name"] . " - Price: ₱" . number_format($product["price"], 2) . PHP_EOL;
}
