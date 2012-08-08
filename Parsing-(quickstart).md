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
            // Each poker site has its own parser so we use a factory to get the right parser.
            IHandHistoryParserFactory handHistoryParserFactory = new HandHistoryParserFactoryImpl();

            // Get the correct parser from the factory.
            IHandHistoryParser handHistoryParser = handHistoryParserFactory.GetFullHandHistoryParser(site);

            try
            {
                // The true causes hand-parse errors to get thrown. If this is false, hand-errors will
                // be silent and null will be returned.
                HandHistory handHistory = handHistoryParser.ParseFullHandHistory(handText, true);
                return handHistory;
            }
            catch (Exception ex) // Catch hand-parsing exceptions
            {
                Console.WriteLine("Parsing Error: {0}", ex.Message); // Example logging.
                return null;
            }

        }
    }
```