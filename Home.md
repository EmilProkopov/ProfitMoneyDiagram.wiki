# 1. The task

In economics and finance, _arbitrage_ is the practice of taking advantage of a price difference between two or more markets: striking a combination of matching deals that capitalize upon the imbalance, the profit being the difference between the market prices.

The task is to create a mobile application that:
1. Applies for data to external API
2. Parces the answear
3. Displays optimal profit that we can get from arbitrage
4. Builds diagram of amount-profit points
5. Dous this in cycle

The diagram should look like this:
![<Image>](https://raw.githubusercontent.com/LabMazurokCom/Blockchain/master/Arbitrage/Pictures/OnLine_Profit_Amount.png)

### About choosing _optimal_ point

Here _"amount"_ means amount of money we use to make the necessary deals.

 With the growth of amount, the percentage of income decreases as we conclude transactions at a higher ask price and lower bid-price. The volume of ask and bid orders changes with time, so it makes sense not to invest the maximum possible amount of money to obtain the maximum benefit at the current time, and choose some _"optimal"_ value. This approach will reduce the risk and at the same time decrease of profit will be insignificant. In addition, it saves funds for possible transactions at a more favorable price in future. To implement this approach, we choose a "stop-point" when the slope (or angle) of the slope of the curve is k = 10 times smaller than at the beginning.

# 2. How to use the application

Application starts getting data when it's started so user dousn't have to do anything. User can only chage settings.

The application can work in two modes:
- Getting data about profit points and optimal point from logger (logger-mongo.azurewebsites.net)
- Getting data about bids and asks directly from markets and calculating profit points and optimal point on the user's device

The application contains 2 activities: main activity and settings activity.

Interface of main activity contains:
- text field with currency pair (1)
- text field that shows optimal profit (2)
- text field that shows optimal amount (3)
- diagram with profit-amount points (purple) and optimal point (red) (4)
- list of deals that should be made to get optimal profit (5)
- button with image of gear. When it is pressed, the settings activity is opened. (6)

Interface of settings activity contains various settings:
- update rate in seconds (entered by user)
- currency pair to trade. (We buy and sell first currency to get more second currency)
- mode to use(getting data from logger or getting data directly from markets).

If chosen mode is getting data directly from markets, user also can choose how many top orders to take from each market and from which markets to take them.

![<SCREENSHOTS>](https://raw.githubusercontent.com/EmilProkopov/My-first-application/master/UI.png)

# How it works


# 4. Building application from source code

To build applicaion from source code you'll need a JDK and Android SDK installed.
In terminal change directory to the application's directory and execute the following command:
- gradlew assembleDebug (Windows)
- ./gradlew assembleDebug (Mac or Linux)

The apk file can be found in <application directory>/app/build/outputs/apk/debug

Or you can use the prepared apk file from this repository.