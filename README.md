# stock-portfolio
The python project
# Hardcoded stock prices
stock_prices = {
    "AAPL": 180,
    "TSLA": 250,
    "MSFT": 330,
    "GOOG": 140
}

# Take user input
stock_name = input("Enter stock name: ").upper()
quantity = int(input("Enter quantity: "))

# Check if stock exists
if stock_name in stock_prices:
    price = stock_prices[stock_name]
    total_value = price * quantity

    # Display result
    print("\nStock Portfolio Details")
    print("------------------------")
    print("Stock Name:", stock_name)
    print("Price per Share:", price)
    print("Quantity:", quantity)
    print("Total Investment Value:", total_value)

    # Optional: Save to file
    save = input("\nDo you want to save this result? (yes/no): ").lower()

    if save == "yes":
        with open("portfolio.txt", "a") as file:
            file.write(f"{stock_name}, {quantity}, {total_value}\n")
        print("Data saved to portfolio.txt")

else:
    print("Stock not found in the price list.")
