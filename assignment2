void main() {
  int above70= 0;
  print("====================================");
  print('Size     | Extra shots | Price');
  for (int size = 1; size <= 3; size++) {
    String sizename = '';
    int basePrice = 0;
    if (size == 1) {
      sizename = 'Small ';
      basePrice = 50;
    } else if (size == 2) {
      sizename = 'Medium';
      basePrice = 60;
    } else {
      sizename = 'Large ';
      basePrice = 70;
    }
  print("====================================");
    for (int shots = 0; shots <= 3; shots++) {
      int price = basePrice + (shots * 10);
      if (sizename == 'Large ' && shots > 0) {
        price -= 10;
      }
      if (price > 70) {
        above70++;
      }
      print('$sizename   | $shots           | $price EGP');
    }
  }
  print("====================================");
  print('\nDrinks above 70 EGP: $above70');
}
