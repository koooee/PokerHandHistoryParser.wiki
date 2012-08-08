# QuickStart (Parsing)

This quickstart was designed to get you up parsing poker hand-histories quickly.

## Parser Example

```csharp
    using HandHistories.Objects.GameDescription;
    using HandHistories.Objects.Hand;
    using HandHistories.Parser.Parsers.Factory;
    using HandHistories.Parser.Parsers.Base;

    public class ParserExample
    {
        public HandHistory ParseHand(SiteName site, string handText)
        {
            IHandHistoryParserFactory handHistoryParserFactory = new HandHistoryParserFactoryImpl();
            IHandHistoryParser handHistoryParser = handHistoryParserFactory.GetFullHandHistoryParser(site);

            try
            {
                // The true causes hand-parse errors to get thrown
                HandHistory handHistory = handHistoryParser.ParseFullHandHistory(handText, true);

                return handHistory;
            }
            catch (Exception ex) // Catch hand-parsing exceptions
            {
                Console.WriteLine("Parsing Error: {0}", ex.Message);
                return null;
            }

        }
    }
```