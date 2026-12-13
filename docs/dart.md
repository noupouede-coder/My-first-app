Dart Exercises – Lab 2

Exercise 1: Named Parameters and Default Values

double price({
  required double unit,
  required int quantity,
  double discount = 0,
}) {
  return unit * quantity * (1 - discount);
}

void main() {
  print(price(unit: 1000, quantity: 2));
  print(price(unit: 500, quantity: 3, discount: 0.1));
  print(price(unit: 2000, quantity: 2, discount: 0.2));
}

Exercise 2: Nullable Return Values

String? findTown(String code) {
  const towns = {
    'YDE': 'Yaounde',
    'BUE': 'Buea',
    'DLA': 'Douala',
  };

  return towns[code];
}

void main() {
  print(findTown('YDE') ?? 'Unknown town');
  print(findTown('BUE') ?? 'Unknown town');
  print(findTown('XYZ') ?? 'Unknown town');
}

Exercise 3: Working with Lists

void main() {
  final prices = [300, 600, 800, 400, 1000];

  final expensivePrices = prices
      .where((price) => price > 500)
      .toList();

  final increasedPrices = prices
      .map((price) => price * 1.10)
      .toList();

  final total = prices.fold(
    0,
    (sum, price) => sum + price,
  );

  print('Prices above 500: $expensivePrices');
  print('Prices increased by 10%: $increasedPrices');
  print('Total: $total');
}

Exercise 4: Classes, Getters and Asynchronous Programming

class Product {
  final String name;
  final double price;

  const Product({
    required this.name,
    required this.price,
  });

  String get productName => name;

  String describe() {
    return 'Product: $name, Price: $price';
  }
}

Future<String> loadProduct() async {
  await Future.delayed(const Duration(seconds: 1));
  return 'Product loaded successfully';
}

Future<void> main() async {
  const product = Product(
    name: 'Laptop',
    price: 250000,
  );

  print(product.productName);
  print(product.describe());

  final result = await loadProduct();
  print(result);
}

Conclusion

Through these exercises, I learned about Dart functions, named parameters, nullable values, list operations, classes, constructors, getters and asynchronous programming.
