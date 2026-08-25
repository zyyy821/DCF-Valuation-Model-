# =====================================================================
# EBIT-BASED FCFF DCF STOCK VALUATION PROGRAM
# UBFF3143 / UBFF3403 / UBFF3373 - Project 2
#
#   FCFF = EBIT(1 - T) + D&A - CapEx - change in NWC
#   NWC  = (Current Assets - Cash) - (Current Liabilities - Short Term Debt)
#   Revenue CAGR = (latest revenue / oldest revenue) ^ (1 / years) - 1
#   Levered Beta = Unlevered Beta x [1 + (1 - T) x D/E]   (bottom-up beta)
#   Ke   = Rf + Levered Beta x ERP    Kd = Interest Expense / Total Debt
#   WACC = E/(D+E) x Ke + D/(D+E) x Kd x (1 - T)
#
# Revenue CAGR is the default forecast growth because revenue is more
# stable than FCFF, which swings with CapEx and working capital.
# Rf 3.50% and terminal growth 3.00% are DEFAULT ASSUMPTIONS, not Yahoo
# data. ERP 6.46% is Damodaran's total equity risk premium for Malaysia
# (5.08% mature market + 1.38% country risk premium). All are editable.
# =====================================================================

import yfinance as yf


def get_number(question, default_value):
    # Show the default in brackets. Enter accepts it; bad typing also falls back to it.
    reply = input(f"{question} [{default_value:.2f}]: ")
    try:
        return float(reply)
    except ValueError:
        return default_value


def calculate_nwc(balance, column):
    # NWC = (Current Assets - Cash) - (Current Liabilities - Short Term Debt)
    assets_part = balance.loc["Current Assets"].iloc[column] - balance.loc["Cash And Cash Equivalents"].iloc[column]
    debts_part = balance.loc["Current Liabilities"].iloc[column] - balance.loc["Current Debt"].iloc[column]
    return assets_part - debts_part


def calculate_fcff(income, cashflow, balance, column):
    # FCFF = EBIT(1 - T) + D&A - CapEx - change in NWC
    ebit = income.loc["EBIT"].iloc[column]
    tax_rate = income.loc["Tax Provision"].iloc[column] / income.loc["Pretax Income"].iloc[column]
    capex = 0 - cashflow.loc["Capital Expenditure"].iloc[column]
    change_in_nwc = calculate_nwc(balance, column) - calculate_nwc(balance, column + 1)
    return ebit * (1 - tax_rate) + cashflow.loc["Depreciation And Amortization"].iloc[column] - capex - change_in_nwc


def calculate_cagr(revenue):
    # Revenue CAGR = (latest revenue / oldest revenue) ^ (1 / number of years) - 1
    return (revenue.iloc[0] / revenue.iloc[-1]) ** (1 / (len(revenue) - 1)) - 1


def calculate_wacc(income, info, risk_free, equity_premium, unlevered_beta):
    # Levered beta = unlevered beta x [1 + (1 - T) x D/E], then Ke = Rf + Beta x ERP
    equity, debt = info.get("marketCap", 0), info.get("totalDebt", 0)
    tax_rate = income.loc["Tax Provision"].iloc[0] / income.loc["Pretax Income"].iloc[0]
    beta = unlevered_beta * (1 + (1 - tax_rate) * debt / equity)
    cost_of_equity = risk_free + beta * equity_premium
    cost_of_debt = income.loc["Interest Expense"].iloc[0] / debt
    wacc = equity / (equity + debt) * cost_of_equity + debt / (equity + debt) * cost_of_debt * (1 - tax_rate)
    return wacc, cost_of_equity, cost_of_debt, beta


def value_per_share(base_fcff, growth, wacc, terminal_growth, info, years=5):
    # Forecast FCFF and discount it, add the terminal value discounted back 5 years,
    # then bridge enterprise value to equity value and finally to one share
    total_present_value = 0

    for year in range(1, years + 1):
        forecast = base_fcff * (1 + growth) ** year
        total_present_value = total_present_value + forecast / (1 + wacc) ** year
    enterprise_value = total_present_value + forecast * (1 + terminal_growth) / (wacc - terminal_growth) / (1 + wacc) ** years
    equity_value = enterprise_value - info.get("totalDebt", 0) + info.get("totalCash", 0)
    return equity_value / info.get("sharesOutstanding", 1), enterprise_value, equity_value


def main():
    # Run the whole valuation from start to end
    stock = yf.Ticker(input("Enter ticker: "))
    income, balance, cashflow, info = stock.income_stmt, stock.balance_sheet, stock.cashflow, stock.info
    price = info.get("currentPrice", info.get("regularMarketPrice", 0))

    try:
        base_fcff = calculate_fcff(income, cashflow, balance, 0)
        cagr = calculate_cagr(income.loc["Total Revenue"].dropna())
    except Exception:
        return print("Data not available. Check the ticker, or a needed Yahoo Finance row is missing.")

    risk_free = get_number(f"\n=== EBIT-BASED FCFF DCF STOCK VALUATION ===\nCompany: {info.get('longName', '')}\nStock code: {info.get('symbol', '')}\nCurrent market price: {info.get('currency', '')} {price:.2f}\nHistorical Revenue CAGR: {cagr * 100:.2f}%\n\nRisk-free rate (%)", 3.50) / 100
    equity_premium = get_number("Equity risk premium (%)", 6.46) / 100
    unlevered_beta = get_number(f"Industry unlevered beta (Yahoo's regression beta is {info.get('beta', 1.0):.2f})", 0.70)
    wacc, cost_of_equity, cost_of_debt, beta = calculate_wacc(income, info, risk_free, equity_premium, unlevered_beta)
    growth = get_number(f"\nLevered beta: {beta:.2f}   Cost of equity: {cost_of_equity * 100:.2f}%   Cost of debt: {cost_of_debt * 100:.2f}%\nWACC: {wacc * 100:.2f}%   <-- terminal growth must be well below this\n\nForecast growth rate (%)", cagr * 100) / 100
    terminal_growth = get_number("Terminal growth rate (%)", 3.00) / 100

    while wacc <= terminal_growth:
        terminal_growth = get_number(f"ERROR: terminal growth must be lower than the WACC of {wacc * 100:.2f}%. Enter a lower rate (%)", 3.00) / 100
    value, enterprise_value, equity_value = value_per_share(base_fcff, growth, wacc, terminal_growth, info)
    print(f"\nForecast growth: {growth * 100:.2f}%   Terminal growth: {terminal_growth * 100:.2f}%\nEnterprise value (million): {enterprise_value / 1000000:.2f}\nEquity value (million): {equity_value / 1000000:.2f}\nIntrinsic value per share: {info.get('currency', '')} {value:.2f}   Upside/Downside: {(value / price - 1) * 100:.2f}%\n\n--- SENSITIVITY: INTRINSIC VALUE PER SHARE ---\n                  terminal 1.0%   terminal 2.0%   terminal 3.0%")

    for test_wacc in [wacc - 0.01, wacc, wacc + 0.01]:
        row = f"  WACC {test_wacc * 100:5.2f}%  "
        for test_growth in [0.01, 0.02, 0.03]:
            row = row + f"{value_per_share(base_fcff, growth, test_wacc, test_growth, info)[0]:16.2f}"
        print(row)


main()
