import React, { useState, useEffect, useMemo } from 'react';
import { PieChart, Activity, ShieldCheck, TrendingUp, AlertCircle, CheckCircle2, SlidersHorizontal } from 'lucide-react';

// --- 1. HISTORICAL DATA (Converted to SGD) ---
const priceData = {
  "Income Portfolio": [1.03, 1.07, 1.08, 1.11, 1.16, 1.20],
  "Global ETF (SGD)": [1.047, 1.085, 1.121, 1.146, 1.241, 1.297],
  "Asia ETF (SGD)": [1.03, 1.10, 1.12, 1.18, 1.25, 1.28],
  "Global Plus (SGD)": [1.02, 1.06, 1.08, 1.10, 1.15, 1.19],
  "SaveUp Portfolio": [1.005, 1.03, 1.045, 1.06, 1.075, 1.085]
};

const RISK_FREE_RATE = 0.005; 
const SIMULATION_ITERATIONS = 15000;

const fundColors = {
  "Income Portfolio": "bg-blue-500",
  "Global ETF (SGD)": "bg-indigo-600",
  "Asia ETF (SGD)": "bg-emerald-500",
  "Global Plus (SGD)": "bg-purple-500",
  "SaveUp Portfolio": "bg-teal-400"
};

export default function App() {
  // --- STATE ---
  const [selectedFunds, setSelectedFunds] = useState(Object.keys(priceData));
  const [strategy, setStrategy] = useState('maxSharpe'); 
  const [roundTo10, setRoundTo10] = useState(true); // Default toggled ON
  
  const [rawSimulationResult, setRawSimulationResult] = useState(null);
  const [isCalculating, setIsCalculating] = useState(false);

  // --- MATH & STATS ENGINE ---
  const stats = useMemo(() => {
    const returns = {};
    const means = {};
    const funds = Object.keys(priceData);

    funds.forEach(fund => {
      const prices = priceData[fund];
      const fundReturns = [];
      for (let i = 1; i < prices.length; i++) {
        fundReturns.push((prices[i] / prices[i - 1]) - 1);
      }
      returns[fund] = fundReturns;
      means[fund] = fundReturns.reduce((a, b) => a + b, 0) / fundReturns.length;
    });

    const covMatrix = {};
    funds.forEach(f1 => {
      covMatrix[f1] = {};
      funds.forEach(f2 => {
        let cov = 0;
        const n = returns[f1].length;
        for (let i = 0; i < n; i++) {
          cov += (returns[f1][i] - means[f1]) * (returns[f2][i] - means[f2]);
        }
        covMatrix[f1][f2] = cov / (n - 1); 
      });
    });

    return { means, covMatrix };
  }, []);

  // --- MONTE CARLO OPTIMIZER (Calculates Exact Raw Weights) ---
  useEffect(() => {
    if (selectedFunds.length === 0) {
      setRawSimulationResult(null);
      return;
    }

    setIsCalculating(true);

    setTimeout(() => {
      let bestWeights = [];
      let targetValue = strategy === 'maxSharpe' ? -Infinity : Infinity;
      let bestPortfolioStats = { ret: 0, risk: 0, sharpe: 0 };

      if (selectedFunds.length === 1) {
        const fund = selectedFunds[0];
        const ret = stats.means[fund];
        const risk = Math.sqrt(stats.covMatrix[fund][fund]);
        setRawSimulationResult({
          weights: [1.0],
          stats: { ret, risk, sharpe: (ret - RISK_FREE_RATE) / risk }
        });
        setIsCalculating(false);
        return;
      }

      for (let i = 0; i < SIMULATION_ITERATIONS; i++) {
        let weights = selectedFunds.map(() => Math.random());
        const sum = weights.reduce((a, b) => a + b, 0);
        weights = weights.map(w => w / sum);

        let pRet = 0;
        for (let j = 0; j < selectedFunds.length; j++) {
          pRet += weights[j] * stats.means[selectedFunds[j]];
        }

        let pVar = 0;
        for (let j = 0; j < selectedFunds.length; j++) {
          for (let k = 0; k < selectedFunds.length; k++) {
            pVar += weights[j] * weights[k] * stats.covMatrix[selectedFunds[j]][selectedFunds[k]];
          }
        }
        const pRisk = Math.sqrt(pVar);
        const pSharpe = (pRet - RISK_FREE_RATE) / pRisk;

        if (strategy === 'maxSharpe' && pSharpe > targetValue) {
          targetValue = pSharpe;
          bestWeights = weights;
          bestPortfolioStats = { ret: pRet, risk: pRisk, sharpe: pSharpe };
        } else if (strategy === 'minRisk' && pRisk < targetValue) {
          targetValue = pRisk;
          bestWeights = weights;
          bestPortfolioStats = { ret: pRet, risk: pRisk, sharpe: pSharpe };
        }
      }

      setRawSimulationResult({ weights: bestWeights, stats: bestPortfolioStats });
      setIsCalculating(false);
    }, 50); 
  }, [selectedFunds, strategy, stats]);

  // --- ROUNDING & RE-CALCULATION ENGINE ---
  const displayResults = useMemo(() => {
    if (!rawSimulationResult) return null;

    let finalWeightsMap = {};
    let finalStats = rawSimulationResult.stats;

    if (!roundTo10) {
      // Use exact percentages (rounded for display only)
      selectedFunds.forEach((fund, idx) => {
        finalWeightsMap[fund] = (rawSimulationResult.weights[idx] * 100).toFixed(1);
      });
    } else {
      // 1. Largest Remainder Method for exact 10% steps
      let mapped = selectedFunds.map((fund, idx) => {
        let rawToken = rawSimulationResult.weights[idx] * 10;
        return {
          fund,
          idx,
          floorToken: Math.floor(rawToken),
          remainder: rawToken - Math.floor(rawToken)
        };
      });

      let allocatedTokens = mapped.reduce((sum, item) => sum + item.floorToken, 0);
      let tokensToDistribute = 10 - allocatedTokens;

      mapped.sort((a, b) => b.remainder - a.remainder);
      for (let i = 0; i < tokensToDistribute; i++) {
        mapped[i].floorToken += 1;
      }

      let roundedDecimals = [];
      
      mapped.forEach(item => {
        finalWeightsMap[item.fund] = (item.floorToken * 10).toFixed(1);
      });

      // Maintain original array order for math calculation
      selectedFunds.forEach((fund, idx) => {
        let tokenItem = mapped.find(m => m.fund === fund);
        roundedDecimals[idx] = tokenItem.floorToken / 10;
      });

      // 2. Recalculate portfolio stats based on the new rounded weights
      let pRet = 0;
      for (let j = 0; j < selectedFunds.length; j++) {
        pRet += roundedDecimals[j] * stats.means[selectedFunds[j]];
      }
      let pVar = 0;
      for (let j = 0; j < selectedFunds.length; j++) {
        for (let k = 0; k < selectedFunds.length; k++) {
          pVar += roundedDecimals[j] * roundedDecimals[k] * stats.covMatrix[selectedFunds[j]][selectedFunds[k]];
        }
      }
      const pRisk = Math.sqrt(pVar);
      finalStats = {
        ret: pRet,
        risk: pRisk,
        sharpe: (pRet - RISK_FREE_RATE) / pRisk
      };
    }

    // Sort descending for display purposes
    const sortedWeights = Object.fromEntries(
      Object.entries(finalWeightsMap).sort(([, a], [, b]) => b - a)
    );

    return { weights: sortedWeights, stats: finalStats };
  }, [rawSimulationResult, roundTo10, selectedFunds, stats]);

  // --- HANDLERS ---
  const toggleFund = (fund) => {
    setSelectedFunds(prev =>
      prev.includes(fund) ? prev.filter(f => f !== fund) : [...prev, fund]
    );
  };

  return (
    <div className="min-h-screen bg-slate-50 text-slate-900 p-4 md:p-8 font-sans">
      <div className="max-w-5xl mx-auto space-y-6">
        
        {/* HEADER */}
        <div className="bg-white rounded-2xl p-6 shadow-sm border border-slate-200 flex flex-col sm:flex-row sm:items-center justify-between">
          <div>
            <div className="flex items-center space-x-3 mb-2">
              <PieChart className="w-8 h-8 text-indigo-600" />
              <h1 className="text-2xl font-bold tracking-tight">Smart Portfolio Optimizer</h1>
            </div>
            <p className="text-slate-500">Calculate the mathematically ideal allocation using your historical data.</p>
          </div>
          
          {/* Rounding Toggle Button */}
          <button
            onClick={() => setRoundTo10(!roundTo10)}
            className={`mt-4 sm:mt-0 px-4 py-3 rounded-xl flex items-center space-x-3 transition-all border-2 ${
              roundTo10 
                ? 'bg-indigo-600 text-white border-indigo-600 hover:bg-indigo-700' 
                : 'bg-white text-slate-600 border-slate-200 hover:border-slate-300'
            }`}
          >
            <SlidersHorizontal className={`w-5 h-5 ${roundTo10 ? 'text-indigo-200' : 'text-slate-400'}`} />
            <div className="text-left leading-tight">
              <div className="font-bold text-sm">Snap to 10%</div>
              <div className={`text-xs ${roundTo10 ? 'text-indigo-200' : 'text-slate-400'}`}>Easy Execution</div>
            </div>
            <div className={`w-10 h-6 rounded-full ml-4 p-1 transition-colors ${roundTo10 ? 'bg-indigo-400' : 'bg-slate-200'}`}>
              <div className={`w-4 h-4 rounded-full bg-white shadow-sm transition-transform ${roundTo10 ? 'translate-x-4' : 'translate-x-0'}`}></div>
            </div>
          </button>
        </div>

        <div className="grid grid-cols-1 lg:grid-cols-12 gap-6">
          
          {/* LEFT COLUMN: CONTROLS */}
          <div className="lg:col-span-5 space-y-6">
            
            <div className="bg-white rounded-2xl p-6 shadow-sm border border-slate-200 space-y-4">
              <h2 className="text-sm font-bold text-slate-400 uppercase tracking-wider">1. Choose Strategy</h2>
              <div className="grid grid-cols-1 gap-3">
                <button
                  onClick={() => setStrategy('maxSharpe')}
                  className={`p-4 rounded-xl border-2 text-left transition-all flex items-start space-x-3 ${
                    strategy === 'maxSharpe' ? 'border-indigo-600 bg-indigo-50/50' : 'border-slate-100 hover:border-slate-200 bg-white'
                  }`}
                >
                  <TrendingUp className={`w-5 h-5 mt-0.5 ${strategy === 'maxSharpe' ? 'text-indigo-600' : 'text-slate-400'}`} />
                  <div>
                    <div className={`font-semibold ${strategy === 'maxSharpe' ? 'text-indigo-900' : 'text-slate-700'}`}>Max Return (Highest Sharpe)</div>
                    <div className="text-xs text-slate-500 mt-1">Maximizes your returns relative to the risk you are taking. Best for long-term growth.</div>
                  </div>
                </button>
                
                <button
                  onClick={() => setStrategy('minRisk')}
                  className={`p-4 rounded-xl border-2 text-left transition-all flex items-start space-x-3 ${
                    strategy === 'minRisk' ? 'border-emerald-600 bg-emerald-50/50' : 'border-slate-100 hover:border-slate-200 bg-white'
                  }`}
                >
                  <ShieldCheck className={`w-5 h-5 mt-0.5 ${strategy === 'minRisk' ? 'text-emerald-600' : 'text-slate-400'}`} />
                  <div>
                    <div className={`font-semibold ${strategy === 'minRisk' ? 'text-emerald-900' : 'text-slate-700'}`}>Lowest Risk (Min Volatility)</div>
                    <div className="text-xs text-slate-500 mt-1">Focuses purely on minimizing price swings and drawdowns. Favors stable assets.</div>
                  </div>
                </button>
              </div>
            </div>

            <div className="bg-white rounded-2xl p-6 shadow-sm border border-slate-200 space-y-4">
              <h2 className="text-sm font-bold text-slate-400 uppercase tracking-wider">2. Include Funds</h2>
              <div className="space-y-2">
                {Object.keys(priceData).map(fund => (
                  <label key={fund} className="flex items-center space-x-3 p-3 rounded-xl hover:bg-slate-50 cursor-pointer border border-transparent hover:border-slate-100 transition-colors">
                    <input
                      type="checkbox"
                      checked={selectedFunds.includes(fund)}
                      onChange={() => toggleFund(fund)}
                      className="w-5 h-5 rounded border-slate-300 text-indigo-600 focus:ring-indigo-500"
                    />
                    <div className="flex items-center space-x-2">
                      <div className={`w-3 h-3 rounded-full ${fundColors[fund]}`}></div>
                      <span className="font-medium text-slate-700">{fund}</span>
                    </div>
                  </label>
                ))}
              </div>
              {selectedFunds.length === 0 && (
                <div className="p-3 bg-red-50 text-red-600 rounded-lg text-sm flex items-center space-x-2">
                  <AlertCircle className="w-4 h-4" />
                  <span>Please select at least one fund.</span>
                </div>
              )}
            </div>

          </div>

          {/* RIGHT COLUMN: RESULTS */}
          <div className="lg:col-span-7">
            <div className="bg-white rounded-2xl p-6 shadow-sm border border-slate-200 h-full flex flex-col">
              <h2 className="text-sm font-bold text-slate-400 uppercase tracking-wider mb-6">3. Optimal Allocation</h2>
              
              {isCalculating || !displayResults ? (
                <div className="flex-grow flex flex-col items-center justify-center space-y-4 text-slate-400 py-12">
                  <Activity className="w-8 h-8 animate-pulse text-indigo-400" />
                  <p>Running Monte Carlo Simulation...</p>
                </div>
              ) : (
                <div className="space-y-8 flex-grow flex flex-col">
                  
                  {/* Visual Allocation Bar */}
                  <div className="h-4 w-full rounded-full overflow-hidden flex bg-slate-100">
                    {Object.entries(displayResults.weights).map(([fund, weight]) => {
                      if (parseFloat(weight) === 0) return null;
                      return (
                        <div
                          key={fund}
                          style={{ width: `${weight}%` }}
                          className={`h-full ${fundColors[fund]} transition-all duration-700 ease-out`}
                          title={`${fund}: ${weight}%`}
                        />
                      );
                    })}
                  </div>

                  {/* Fund Breakdown List */}
                  <div className="space-y-3 flex-grow">
                    {Object.entries(displayResults.weights).map(([fund, weight]) => {
                      const numWeight = parseFloat(weight);
                      if (numWeight < 0.1) return null; 
                      return (
                        <div key={fund} className="flex items-center justify-between p-3 rounded-xl bg-slate-50 border border-slate-100">
                          <div className="flex items-center space-x-3">
                            <div className={`w-4 h-4 rounded-full shadow-sm ${fundColors[fund]}`}></div>
                            <span className="font-semibold text-slate-700">{fund}</span>
                          </div>
                          <div className="font-mono text-xl font-bold text-slate-900">
                            {numWeight.toFixed(roundTo10 ? 0 : 1)}%
                          </div>
                        </div>
                      );
                    })}
                    
                    {/* Excluded assets list */}
                    {Object.entries(displayResults.weights).some(([_, w]) => parseFloat(w) < 0.1) && (
                      <div className="pt-4 border-t border-slate-100">
                        <p className="text-xs text-slate-400 mb-2 uppercase font-semibold">0% Allocation (Mathematically Excluded):</p>
                        <div className="flex flex-wrap gap-2">
                          {Object.entries(displayResults.weights)
                            .filter(([_, w]) => parseFloat(w) < 0.1)
                            .map(([fund]) => (
                              <span key={fund} className="text-xs px-2 py-1 bg-slate-100 text-slate-500 rounded-md">
                                {fund}
                              </span>
                            ))}
                        </div>
                      </div>
                    )}
                  </div>

                  {/* Portfolio Statistics */}
                  <div className="grid grid-cols-1 sm:grid-cols-3 gap-4 pt-6 border-t border-slate-100 mt-auto">
                    <div className="p-4 bg-indigo-50/50 rounded-xl text-center sm:text-left">
                      <div className="text-xs text-indigo-600/80 font-bold uppercase mb-1">Expected Return</div>
                      <div className="text-2xl font-bold text-indigo-900">
                        {(displayResults.stats.ret * 100).toFixed(2)}% <span className="text-xs font-normal text-indigo-600 block sm:inline">/ period</span>
                      </div>
                    </div>
                    <div className="p-4 bg-emerald-50/50 rounded-xl text-center sm:text-left">
                      <div className="text-xs text-emerald-600/80 font-bold uppercase mb-1">Volatility (Risk)</div>
                      <div className="text-2xl font-bold text-emerald-900">
                        {(displayResults.stats.risk * 100).toFixed(2)}%
                      </div>
                    </div>
                    <div className="p-4 bg-slate-50 rounded-xl text-center sm:text-left">
                      <div className="text-xs text-slate-500 font-bold uppercase mb-1">Sharpe Ratio</div>
                      <div className="text-2xl font-bold text-slate-800">
                        {displayResults.stats.sharpe.toFixed(2)}
                      </div>
                    </div>
                  </div>
                  
                  <div className="flex items-start space-x-2 text-xs text-slate-500 bg-white p-3 rounded-lg border border-slate-200">
                    <CheckCircle2 className={`w-4 h-4 flex-shrink-0 ${roundTo10 ? 'text-indigo-500' : 'text-emerald-500'}`} />
                    <p>
                      {roundTo10 
                        ? "Weights rounded to 10%. Stats shown are explicitly recalculated based on these rounded weights, ensuring math is perfectly accurate to what you're buying." 
                        : "Showing exact decimals based on 15,000 Monte Carlo simulations using historical correlations from your supplied charts."}
                    </p>
                  </div>

                </div>
              )}
            </div>
          </div>

        </div>
      </div>
    </div>
  );
}