import java.util.Scanner;

class Stock {
    String name;
    double price;

    Stock(String name, double price) {
        this.name = name;
        this.price = price;
    }
}

public class StockTradingPlatform {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        Stock stock = new Stock("TCS", 3500.0);

        int sharesOwned = 0;
        double balance = 100000.0;

        while (true) {
            System.out.println("\n===== STOCK TRADING PLATFORM =====");
            System.out.println("1. View Stock");
            System.out.println("2. Buy Shares");
            System.out.println("3. Sell Shares");
            System.out.println("4. View Portfolio");
            System.out.println("5. Exit");
            System.out.print("Enter your choice: ");

            int choice = sc.nextInt();

            switch (choice) {
                case 1:
                    System.out.println("Stock: " + stock.name);
                    System.out.println("Price per Share: Rs." + stock.price);
                    break;

                case 2:
                    System.out.print("Enter number of shares to buy: ");
                    int buy = sc.nextInt();
                    double buyCost = buy * stock.price;

                    if (buyCost <= balance) {
                        sharesOwned += buy;
                        balance -= buyCost;
                        System.out.println("Purchase Successful!");
                    } else {
                        System.out.println("Insufficient Balance!");
                    }
                    break;

                case 3:
                    System.out.print("Enter number of shares to sell: ");
                    int sell = sc.nextInt();

                    if (sell <= sharesOwned) {
                        sharesOwned -= sell;
                        balance += sell * stock.price;
                        System.out.println("Sale Successful!");
                    } else {
                        System.out.println("Not enough shares!");
                    }
                    break;

                case 4:
                    System.out.println("Shares Owned: " + sharesOwned);
                    System.out.println("Portfolio Value: Rs." + (sharesOwned * stock.price));
                    System.out.println("Available Balance: Rs." + balance);
                    break;

                case 5:
                    System.out.println("Thank You!");
                    sc.close();
                    System.exit(0);

                default:
                    System.out.println("Invalid Choice!");
            }
        }
    }
}
