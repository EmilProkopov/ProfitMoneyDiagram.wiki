# 1. The task



In economics and finance, _arbitrage_ is the practice of taking advantage of a price difference between two or more markets: striking a combination of matching deals that capitalize upon the imbalance, the profit being the difference between the market prices.



The task is to create a mobile application that:

1. Applies for data to external API

2. Parses the answer

3. Displays optimal profit that we can get from arbitrage

4. Builds diagram of amount-profit points

5. Does this in cycle



The diagram should look like this:

![<Image>](https://raw.githubusercontent.com/LabMazurokCom/Blockchain/master/Arbitrage/Pictures/OnLine_Profit_Amount.png)



### About choosing _optimal_ point



Here _"amount"_ means amount of money we use to make the necessary deals.



 With the growth of amount, the percentage of income decreases as we conclude transactions at a higher ask price and lower bid-price. The volume of ask and bid orders changes with time, so it makes sense not to invest the maximum possible amount of money to obtain the maximum benefit at the current time, and choose some _"optimal"_ value. This approach will reduce the risk and at the same time decrease of profit will be insignificant. In addition, it saves funds for possible transactions at a more favorable price in future. To implement this approach, we choose a "stop-point" when the slope (or angle) of the slope of the curve is k = 10 times smaller than at the beginning.



# 2. How to use the application



Application starts getting data when it is started so user doesn't have to do anything. User can only change settings.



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

The code is splitted into five packages.



### ui package

It contains three classes to work with UI:

**MainActivity** - it's method `onCreate` is called when the application is opened. It checks settings and starts new AsyncTask (thread) that gets data from internet and displays it. Depending on settings it may be `SoloAsyncTask` or `LoggerAsyncTask`. When application is closed, method `onStop` is called and all AsyncTasks are cancelled and stop executing. Also it has method `onClick2` that is called when settings button is pressed. It opens the settings activity.



**SettingsActivity** - extends PreferenceActivity and just draws the settings screen. All changed made in this activity are saved automatically.



**DealListAdapter** - an adapter for the list of deals. It's constructor gets `DealListData` object, and then the adapter fills list with data from that object:

`public static class DealViewHolder extends RecyclerView.ViewHolder {

        public TextView dealTextView;

        public DealViewHolder(View itemView) {

            super(itemView);

            dealTextView = (TextView) itemView;

        }

}



public void onBindViewHolder(@NonNull DealViewHolder holder, int position) {

        DecimalFormat df = new DecimalFormat("0",

                DecimalFormatSymbols.getInstance(Locale.ENGLISH));

        df.setMaximumFractionDigits(9);

        String text = data.getTypes().get(position)+" "+df.format(data.getAmounts().get(position))

                +" at "+data.getNames().get(position)

                +"\nfor price of "+df.format(data.getPrices().get(position));

        holder.dealTextView.setText(text);

}`



### network package

Contains classes for objects that are received from logger and markets in JSON format.



### api package

All requests to markets and logger are made using [Retrofit](http://square.github.io/retrofit/) - a type-safe HTTP client for Android and Java.



Package contains single interface MarketApi with methods for making requests to different markets and logger which is used by Retrofit.


Example:

`@GET("/")
Call<List<LabResponse>> getLoggerResponse(@Query("pair") String pair);`

(`LabResponce` is an object parsed from JSON obtained from Logger)



### asynctasks package

Contains two classes that extend AsyncTask.







# 4. Building application from source code



To build application from source code you'll need a JDK and Android SDK installed.

In terminal change directory to the application's directory and execute the following command:

- gradlew assembleDebug (Windows)

- ./gradlew assembleDebug (Mac or Linux)



The apk file can be found in /app/build/outputs/apk/debug



Or you can use the prepared apk file from this repository (app-debug.apk).