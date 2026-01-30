# test24

```
# ================================================================
# Trade File Generation Configuration
# ================================================================
# Based on SwiftGateParser CSV export functionality
# ================================================================

---
# Default configuration
swift:
  trade-file:
    enabled: true
    output-directory: ${user.home}/swift/trade-files
    staging-directory: ${user.home}/swift/gtb-staging
    archive-directory: ${user.home}/swift/trade-files/archive
    move-to-staging: true
    delete-after-move: false
    file-pattern: "{receiverBic}_MT{msgType}_{function}_{date}_{time}.csv"
    date-format: yyyyMMdd
    time-format: HHmmssSS
    delimiter: ","
    include-header: true

---
# Local development profile
spring:
  config:
    activate:
      on-profile: local

swift:
  trade-file:
    enabled: true
    output-directory: /tmp/swift/trade-files
    staging-directory: /tmp/swift/gtb-staging
    archive-directory: /tmp/swift/trade-files/archive

---
# SIT environment
spring:
  config:
    activate:
      on-profile: sit

swift:
  trade-file:
    enabled: true
    output-directory: /app/swift/trade-files
    staging-directory: /app/gtb/staging
    archive-directory: /app/swift/trade-files/archive

---
# Production environment
spring:
  config:
    activate:
      on-profile: prod

swift:
  trade-file:
    enabled: true
    output-directory: /app/swift/trade-files
    staging-directory: /app/gtb/staging
    archive-directory: /app/swift/trade-files/archive
    delete-after-move: true

```


```
import org.springframework.boot.context.properties.ConfigurationProperties;

/**
 * Configuration properties for CSV trade file generation.
 * Based on SwiftGateParser configuration patterns.
 */
@ConfigurationProperties(prefix = "swift.trade-file")
public class TradeFileProperties {

    /**
     * Enable/disable trade file generation
     */
    private boolean enabled = true;

    /**
     * Output directory for generated CSV files
     */
    private String outputDirectory = "/var/swift/trade-files";

    /**
     * GTB staging directory for file transfer
     */
    private String stagingDirectory = "/var/gtb/staging";

    /**
     * Archive directory for processed files
     */
    private String archiveDirectory = "/var/swift/trade-files/archive";

    /**
     * Whether to move files to staging directory after generation
     */
    private boolean moveToStaging = true;

    /**
     * Whether to delete original file after moving to staging
     */
    private boolean deleteAfterMove = false;

    /**
     * File naming pattern: {receiverBic}_MT{msgType}_{function}_{date}_{time}.csv
     */
    private String filePattern = "{receiverBic}_MT{msgType}_{function}_{date}_{time}.csv";

    /**
     * Date format for file naming
     */
    private String dateFormat = "yyyyMMdd";

    /**
     * Time format for file naming
     */
    private String timeFormat = "HHmmssSS";

    /**
     * CSV field delimiter
     */
    private String delimiter = ",";

    /**
     * Whether to include header row in CSV
     */
    private boolean includeHeader = true;

    // Getters and Setters

    public boolean isEnabled() {
        return enabled;
    }

    public void setEnabled(boolean enabled) {
        this.enabled = enabled;
    }

    public String getOutputDirectory() {
        return outputDirectory;
    }

    public void setOutputDirectory(String outputDirectory) {
        this.outputDirectory = outputDirectory;
    }

    public String getStagingDirectory() {
        return stagingDirectory;
    }

    public void setStagingDirectory(String stagingDirectory) {
        this.stagingDirectory = stagingDirectory;
    }

    public String getArchiveDirectory() {
        return archiveDirectory;
    }

    public void setArchiveDirectory(String archiveDirectory) {
        this.archiveDirectory = archiveDirectory;
    }

    public boolean isMoveToStaging() {
        return moveToStaging;
    }

    public void setMoveToStaging(boolean moveToStaging) {
        this.moveToStaging = moveToStaging;
    }

    public boolean isDeleteAfterMove() {
        return deleteAfterMove;
    }

    public void setDeleteAfterMove(boolean deleteAfterMove) {
        this.deleteAfterMove = deleteAfterMove;
    }

    public String getFilePattern() {
        return filePattern;
    }

    public void setFilePattern(String filePattern) {
        this.filePattern = filePattern;
    }

    public String getDateFormat() {
        return dateFormat;
    }

    public void setDateFormat(String dateFormat) {
        this.dateFormat = dateFormat;
    }

    public String getTimeFormat() {
        return timeFormat;
    }

    public void setTimeFormat(String timeFormat) {
        this.timeFormat = timeFormat;
    }

    public String getDelimiter() {
        return delimiter;
    }

    public void setDelimiter(String delimiter) {
        this.delimiter = delimiter;
    }

    public boolean isIncludeHeader() {
        return includeHeader;
    }

    public void setIncludeHeader(boolean includeHeader) {
        this.includeHeader = includeHeader;
    }
}

```

```
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;
import org.springframework.util.StringUtils;

import java.math.BigDecimal;
import java.util.List;

/**
 * Maps Prowide MT540-543 messages to SwiftTradeMessage for CSV generation.
 * Uses Prowide's native sequence access (MT540.SequenceA, MT540.SequenceB, etc.)
 * as recommended in the project guidelines.
 * 
 * This implementation mirrors the SwiftGateParser C# logic for:
 * - MT540Parser.cs (Receive Free)
 * - MT541Parser.cs (Receive Against Payment)
 * - MT542Parser.cs (Deliver Free)
 * - MT543Parser.cs (Deliver Against Payment)
 */
@Component
public class SwiftTradeMessageMapper {

    private static final Logger log = LoggerFactory.getLogger(SwiftTradeMessageMapper.class);

    private static final String SIDE_BUY = "BUY";
    private static final String SIDE_SELL = "SELL";
    private static final String SETTLEMENT_TYPE_EXTERNAL = "External Account Transfer";
    private static final String SETTLEMENT_TYPE_INTERNAL = "Internal Account Transfer";

    /**
     * Map MT540 (Receive Free) to SwiftTradeMessage
     */
    public SwiftTradeMessage mapMT540(MT540 mt540) {
        SwiftTradeMessage msg = new SwiftTradeMessage();
        msg.setSwiftMsgType("540");
        msg.setSide(SIDE_BUY);

        // Process header (Block 1 & 2)
        processHeader(mt540, msg);

        // Process Sequence A - General Information
        processSequenceA_540(mt540, msg);

        // Process Sequence B - Trade Details
        processSequenceB_540(mt540, msg);

        // Process Sequence C - Financial Instrument Account
        processSequenceC_540(mt540, msg);

        // Process Sequence E - Settlement Details (for Receive: Seller/DeliveryAgent)
        processSequenceE_Receive_540(mt540, msg);

        // Apply settlement type mapping
        applySettlementType(msg);

        // Extract security ISO codes from SecDesc or SecurityID
        extractSecurityIsoCodes(msg);

        return msg;
    }

    /**
     * Map MT541 (Receive Against Payment) to SwiftTradeMessage
     */
    public SwiftTradeMessage mapMT541(MT541 mt541) {
        SwiftTradeMessage msg = new SwiftTradeMessage();
        msg.setSwiftMsgType("541");
        msg.setSide(SIDE_BUY);

        // Process header
        processHeader(mt541, msg);

        // Process sequences
        processSequenceA_541(mt541, msg);
        processSequenceB_541(mt541, msg);
        processSequenceC_541(mt541, msg);
        processSequenceE_Receive_541(mt541, msg);

        // Process amount fields (E3 - Amounts)
        processSequenceE3_Amounts(mt541, msg);

        // Apply settlement type mapping
        applySettlementType(msg);

        // Extract security ISO codes
        extractSecurityIsoCodes(msg);

        return msg;
    }

    /**
     * Map MT542 (Deliver Free) to SwiftTradeMessage
     */
    public SwiftTradeMessage mapMT542(MT542 mt542) {
        SwiftTradeMessage msg = new SwiftTradeMessage();
        msg.setSwiftMsgType("542");
        msg.setSide(SIDE_SELL);

        // Process header
        processHeader(mt542, msg);

        // Process sequences
        processSequenceA_542(mt542, msg);
        processSequenceB_542(mt542, msg);
        processSequenceC_542(mt542, msg);

        // Process Sequence E - Settlement Details (for Deliver: Buyer/ReceivingAgent)
        processSequenceE_Deliver_542(mt542, msg);

        // Apply settlement type mapping
        applySettlementType(msg);

        // Extract security ISO codes
        extractSecurityIsoCodes(msg);

        return msg;
    }

    /**
     * Map MT543 (Deliver Against Payment) to SwiftTradeMessage
     */
    public SwiftTradeMessage mapMT543(MT543 mt543) {
        SwiftTradeMessage msg = new SwiftTradeMessage();
        msg.setSwiftMsgType("543");
        msg.setSide(SIDE_SELL);

        // Process header
        processHeader(mt543, msg);

        // Process sequences
        processSequenceA_543(mt543, msg);
        processSequenceB_543(mt543, msg);
        processSequenceC_543(mt543, msg);
        processSequenceE_Deliver_543(mt543, msg);

        // Process amount fields (E3 - Amounts)
        processSequenceE3_Amounts_543(mt543, msg);

        // Apply settlement type mapping
        applySettlementType(msg);

        // Extract security ISO codes
        extractSecurityIsoCodes(msg);

        return msg;
    }

    // ================================================================
    // Header Processing (Block 1 & 2)
    // ================================================================

    private void processHeader(com.prowidesoftware.swift.model.mt.AbstractMT mt, SwiftTradeMessage msg) {
        if (mt.getSwiftMessage() != null) {
            if (mt.getSwiftMessage().getBlock1() != null) {
                msg.setSourceBic(mt.getSwiftMessage().getBlock1().getLogicalTerminal());
            }
            if (mt.getSwiftMessage().getBlock2() != null) {
                var block2 = mt.getSwiftMessage().getBlock2();
                if (block2.isInput()) {
                    var input = (com.prowidesoftware.swift.model.SwiftBlock2Input) block2;
                    msg.setDestinationBic(input.getReceiverAddress());
                }
                msg.setPriority(block2.getMessagePriority());
            }
        }
    }

    // ================================================================
    // MT540 Processing
    // ================================================================

    private void processSequenceA_540(MT540 mt, SwiftTradeMessage msg) {
        MT540.SequenceA seqA = mt.getSequenceA();
        if (seqA == null) return;

        // :23G: Function of the Message
        Field23G f23g = seqA.getFieldByName(Field23G.NAME, Field23G.class);
        if (f23g != null) {
            msg.setFunction(f23g.getFunction());
        }

        // :20C::SEME - Sender's Reference
        for (Field20C f20c : seqA.getFieldsByName(Field20C.NAME, Field20C.class)) {
            if ("SEME".equals(f20c.getQualifier())) {
                msg.setTradeReference(f20c.getReference());
            } else if ("PREV".equals(f20c.getQualifier())) {
                msg.setTradeLinkReference(f20c.getReference());
            }
        }
    }

    private void processSequenceB_540(MT540 mt, SwiftTradeMessage msg) {
        MT540.SequenceB seqB = mt.getSequenceB();
        if (seqB == null) return;

        // :98A::SETT - Settlement Date
        // :98A::TRAD - Trade Date
        for (Field98A f98a : seqB.getFieldsByName(Field98A.NAME, Field98A.class)) {
            if ("SETT".equals(f98a.getQualifier())) {
                msg.setSettleDateyyyyMMdd(f98a.getDate());
            } else if ("TRAD".equals(f98a.getQualifier())) {
                msg.setTradeDateyyyyMMdd(f98a.getDate());
            }
        }

        // :19A::DEAL - Deal Amount
        for (Field19A f19a : seqB.getFieldsByName(Field19A.NAME, Field19A.class)) {
            if ("DEAL".equals(f19a.getQualifier())) {
                msg.setCurrency1(f19a.getCurrency());
                msg.setAmountTypeCode(f19a.getQualifier());
                if (f19a.getAmountBigDecimal() != null) {
                    msg.setAveragePrice(f19a.getAmountBigDecimal());
                }
            }
        }

        // :35B: - Security Identification
        Field35B f35b = seqB.getFieldByName(Field35B.NAME, Field35B.class);
        if (f35b != null) {
            msg.setSecurityId(f35b.getISIN());
            msg.setSecDesc(f35b.getDescription());
        }
    }

    private void processSequenceC_540(MT540 mt, SwiftTradeMessage msg) {
        MT540.SequenceC seqC = mt.getSequenceC();
        if (seqC == null) return;

        // :36B::SETT - Quantity
        for (Field36B f36b : seqC.getFieldsByName(Field36B.NAME, Field36B.class)) {
            if ("SETT".equals(f36b.getQualifier())) {
                if (f36b.getQuantityBigDecimal() != null) {
                    msg.setQuantity(f36b.getQuantityBigDecimal());
                }
            }
        }

        // :97A::SAFE - Safekeeping Account
        for (Field97A f97a : seqC.getFieldsByName(Field97A.NAME, Field97A.class)) {
            if ("SAFE".equals(f97a.getQualifier())) {
                msg.setSfkpAcct(f97a.getAccount());
            }
        }

        // :97A::ACOW - Account Owner
        for (Field97A f97a : seqC.getFieldsByName(Field97A.NAME, Field97A.class)) {
            if ("ACOW".equals(f97a.getQualifier())) {
                msg.setAccountOwnerReference(f97a.getAccount());
            }
        }
    }

    private void processSequenceE_Receive_540(MT540 mt, SwiftTradeMessage msg) {
        MT540.SequenceE seqE = mt.getSequenceE();
        if (seqE == null) return;

        // Settlement Condition Indicator and Code
        for (Field22F f22f : seqE.getFieldsByName(Field22F.NAME, Field22F.class)) {
            if ("STCO".equals(f22f.getQualifier())) {
                msg.setSettlementConditionIndicator(f22f.getIndicator());
            } else if ("SETR".equals(f22f.getQualifier())) {
                msg.setSettlementConditionCode(f22f.getIndicator());
                msg.setSettlementCode(f22f.getIndicator());
            }
        }

        // Process E1 subsequences for party details
        List<MT540.SequenceE1> seqE1List = mt.getSequenceE1List();
        if (seqE1List != null) {
            for (MT540.SequenceE1 seqE1 : seqE1List) {
                processPartyDetails_Receive(seqE1, msg);
            }
        }

        // :94F::PSET - Place of Settlement
        for (Field94F f94f : seqE.getFieldsByName(Field94F.NAME, Field94F.class)) {
            if ("PSET".equals(f94f.getQualifier())) {
                msg.setPlaceOfSettlement(f94f.getIdentifierCode());
            }
        }
    }

    private void processPartyDetails_Receive(MT540.SequenceE1 seqE1, SwiftTradeMessage msg) {
        // :95P: or :95R: - Party Identification
        for (Field95P f95p : seqE1.getFieldsByName(Field95P.NAME, Field95P.class)) {
            String qualifier = f95p.getQualifier();
            String bic = f95p.getBIC();

            switch (qualifier) {
                case "SELL":
                    msg.setSellerBic(bic);
                    msg.setSellerId(bic);
                    break;
                case "DEAG":
                    msg.setDeliveryAgentBic(bic);
                    msg.setDeliveryAgentId(bic);
                    break;
            }
        }

        // :97A::SAFE - Safe Account for parties
        for (Field97A f97a : seqE1.getFieldsByName(Field97A.NAME, Field97A.class)) {
            if ("SAFE".equals(f97a.getQualifier())) {
                // Context-dependent assignment based on preceding :95P:
                // This is simplified; may need refinement based on actual message structure
                if (msg.getSellerSafeAcct() == null && msg.getSellerBic() != null) {
                    msg.setSellerSafeAcct(f97a.getAccount());
                } else if (msg.getDeliveryAgentSafeAcct() == null && msg.getDeliveryAgentBic() != null) {
                    msg.setDeliveryAgentSafeAcct(f97a.getAccount());
                }
            }
        }

        // :95R: - Proprietary Party ID
        for (Field95R f95r : seqE1.getFieldsByName(Field95R.NAME, Field95R.class)) {
            String qualifier = f95r.getQualifier();
            if ("SELL".equals(qualifier)) {
                msg.setSellerCode(f95r.getProprietaryCode());
            }
        }
    }

    // ================================================================
    // MT541 Processing (similar to MT540 but with amounts)
    // ================================================================

    private void processSequenceA_541(MT541 mt, SwiftTradeMessage msg) {
        MT541.SequenceA seqA = mt.getSequenceA();
        if (seqA == null) return;

        Field23G f23g = seqA.getFieldByName(Field23G.NAME, Field23G.class);
        if (f23g != null) {
            msg.setFunction(f23g.getFunction());
        }

        for (Field20C f20c : seqA.getFieldsByName(Field20C.NAME, Field20C.class)) {
            if ("SEME".equals(f20c.getQualifier())) {
                msg.setTradeReference(f20c.getReference());
            } else if ("PREV".equals(f20c.getQualifier())) {
                msg.setTradeLinkReference(f20c.getReference());
            }
        }
    }

    private void processSequenceB_541(MT541 mt, SwiftTradeMessage msg) {
        MT541.SequenceB seqB = mt.getSequenceB();
        if (seqB == null) return;

        for (Field98A f98a : seqB.getFieldsByName(Field98A.NAME, Field98A.class)) {
            if ("SETT".equals(f98a.getQualifier())) {
                msg.setSettleDateyyyyMMdd(f98a.getDate());
            } else if ("TRAD".equals(f98a.getQualifier())) {
                msg.setTradeDateyyyyMMdd(f98a.getDate());
            }
        }

        for (Field19A f19a : seqB.getFieldsByName(Field19A.NAME, Field19A.class)) {
            if ("DEAL".equals(f19a.getQualifier())) {
                msg.setCurrency1(f19a.getCurrency());
                msg.setAmountTypeCode(f19a.getQualifier());
                if (f19a.getAmountBigDecimal() != null) {
                    msg.setAveragePrice(f19a.getAmountBigDecimal());
                }
            }
        }

        Field35B f35b = seqB.getFieldByName(Field35B.NAME, Field35B.class);
        if (f35b != null) {
            msg.setSecurityId(f35b.getISIN());
            msg.setSecDesc(f35b.getDescription());
        }
    }

    private void processSequenceC_541(MT541 mt, SwiftTradeMessage msg) {
        MT541.SequenceC seqC = mt.getSequenceC();
        if (seqC == null) return;

        for (Field36B f36b : seqC.getFieldsByName(Field36B.NAME, Field36B.class)) {
            if ("SETT".equals(f36b.getQualifier())) {
                if (f36b.getQuantityBigDecimal() != null) {
                    msg.setQuantity(f36b.getQuantityBigDecimal());
                }
            }
        }

        for (Field97A f97a : seqC.getFieldsByName(Field97A.NAME, Field97A.class)) {
            if ("SAFE".equals(f97a.getQualifier())) {
                msg.setSfkpAcct(f97a.getAccount());
            } else if ("ACOW".equals(f97a.getQualifier())) {
                msg.setAccountOwnerReference(f97a.getAccount());
            }
        }
    }

    private void processSequenceE_Receive_541(MT541 mt, SwiftTradeMessage msg) {
        MT541.SequenceE seqE = mt.getSequenceE();
        if (seqE == null) return;

        for (Field22F f22f : seqE.getFieldsByName(Field22F.NAME, Field22F.class)) {
            if ("STCO".equals(f22f.getQualifier())) {
                msg.setSettlementConditionIndicator(f22f.getIndicator());
            } else if ("SETR".equals(f22f.getQualifier())) {
                msg.setSettlementConditionCode(f22f.getIndicator());
                msg.setSettlementCode(f22f.getIndicator());
            }
        }

        List<MT541.SequenceE1> seqE1List = mt.getSequenceE1List();
        if (seqE1List != null) {
            for (MT541.SequenceE1 seqE1 : seqE1List) {
                processPartyDetails_Receive_541(seqE1, msg);
            }
        }

        for (Field94F f94f : seqE.getFieldsByName(Field94F.NAME, Field94F.class)) {
            if ("PSET".equals(f94f.getQualifier())) {
                msg.setPlaceOfSettlement(f94f.getIdentifierCode());
            }
        }
    }

    private void processPartyDetails_Receive_541(MT541.SequenceE1 seqE1, SwiftTradeMessage msg) {
        for (Field95P f95p : seqE1.getFieldsByName(Field95P.NAME, Field95P.class)) {
            String qualifier = f95p.getQualifier();
            String bic = f95p.getBIC();

            switch (qualifier) {
                case "SELL":
                    msg.setSellerBic(bic);
                    msg.setSellerId(bic);
                    break;
                case "DEAG":
                    msg.setDeliveryAgentBic(bic);
                    msg.setDeliveryAgentId(bic);
                    break;
            }
        }

        for (Field97A f97a : seqE1.getFieldsByName(Field97A.NAME, Field97A.class)) {
            if ("SAFE".equals(f97a.getQualifier())) {
                if (msg.getSellerSafeAcct() == null && msg.getSellerBic() != null) {
                    msg.setSellerSafeAcct(f97a.getAccount());
                } else if (msg.getDeliveryAgentSafeAcct() == null && msg.getDeliveryAgentBic() != null) {
                    msg.setDeliveryAgentSafeAcct(f97a.getAccount());
                }
            }
        }

        for (Field95R f95r : seqE1.getFieldsByName(Field95R.NAME, Field95R.class)) {
            if ("SELL".equals(f95r.getQualifier())) {
                msg.setSellerCode(f95r.getProprietaryCode());
            }
        }
    }

    /**
     * Process E3 amounts for MT541 (Against Payment)
     */
    private void processSequenceE3_Amounts(MT541 mt, SwiftTradeMessage msg) {
        List<MT541.SequenceE3> seqE3List = mt.getSequenceE3List();
        if (seqE3List == null) return;

        for (MT541.SequenceE3 seqE3 : seqE3List) {
            for (Field19A f19a : seqE3.getFieldsByName(Field19A.NAME, Field19A.class)) {
                String qualifier = f19a.getQualifier();
                String currency = f19a.getCurrency();
                BigDecimal amount = f19a.getAmountBigDecimal();

                switch (qualifier) {
                    case "SETT":
                        msg.setSettlementAmountCurrency(currency);
                        msg.setSettlementAmount(amount);
                        msg.setSettlementAmountAsString(f19a.getAmount());
                        break;
                    case "DEAL":
                        msg.setDealAmountCurrency(currency);
                        msg.setDealAmount(amount);
                        msg.setDealAmountAsString(f19a.getAmount());
                        break;
                    case "ACRU":
                        msg.setAccrualAmountCurrency(currency);
                        msg.setAccrualAmount(amount);
                        msg.setAccrualAmountAsString(f19a.getAmount());
                        break;
                    case "CHAR":
                        msg.setChargesAndFeesAmountCurrency(currency);
                        msg.setChargesAndFeesAmount(amount);
                        msg.setChargesAndFeesAmountAsString(f19a.getAmount());
                        break;
                    case "EXEC":
                        msg.setExecutingBrokerAmountCurrency(currency);
                        msg.setExecutingBrokerAmount(amount);
                        msg.setExecutingBrokerAmountAsString(f19a.getAmount());
                        break;
                    case "LOCL":
                        msg.setLocalTaxAmountCurrency(currency);
                        msg.setLocalTaxAmount(amount);
                        msg.setLocalTaxAmountAsString(f19a.getAmount());
                        break;
                    case "LOCO":
                        msg.setForwardComm(amount);
                        break;
                }
            }
        }
    }

    // ================================================================
    // MT542 Processing (Deliver - uses Buyer/ReceivingAgent)
    // ================================================================

    private void processSequenceA_542(MT542 mt, SwiftTradeMessage msg) {
        MT542.SequenceA seqA = mt.getSequenceA();
        if (seqA == null) return;

        Field23G f23g = seqA.getFieldByName(Field23G.NAME, Field23G.class);
        if (f23g != null) {
            msg.setFunction(f23g.getFunction());
        }

        for (Field20C f20c : seqA.getFieldsByName(Field20C.NAME, Field20C.class)) {
            if ("SEME".equals(f20c.getQualifier())) {
                msg.setTradeReference(f20c.getReference());
            } else if ("PREV".equals(f20c.getQualifier())) {
                msg.setTradeLinkReference(f20c.getReference());
            }
        }
    }

    private void processSequenceB_542(MT542 mt, SwiftTradeMessage msg) {
        MT542.SequenceB seqB = mt.getSequenceB();
        if (seqB == null) return;

        for (Field98A f98a : seqB.getFieldsByName(Field98A.NAME, Field98A.class)) {
            if ("SETT".equals(f98a.getQualifier())) {
                msg.setSettleDateyyyyMMdd(f98a.getDate());
            } else if ("TRAD".equals(f98a.getQualifier())) {
                msg.setTradeDateyyyyMMdd(f98a.getDate());
            }
        }

        for (Field19A f19a : seqB.getFieldsByName(Field19A.NAME, Field19A.class)) {
            if ("DEAL".equals(f19a.getQualifier())) {
                msg.setCurrency1(f19a.getCurrency());
                msg.setAmountTypeCode(f19a.getQualifier());
                if (f19a.getAmountBigDecimal() != null) {
                    msg.setAveragePrice(f19a.getAmountBigDecimal());
                }
            }
        }

        Field35B f35b = seqB.getFieldByName(Field35B.NAME, Field35B.class);
        if (f35b != null) {
            msg.setSecurityId(f35b.getISIN());
            msg.setSecDesc(f35b.getDescription());
        }
    }

    private void processSequenceC_542(MT542 mt, SwiftTradeMessage msg) {
        MT542.SequenceC seqC = mt.getSequenceC();
        if (seqC == null) return;

        for (Field36B f36b : seqC.getFieldsByName(Field36B.NAME, Field36B.class)) {
            if ("SETT".equals(f36b.getQualifier())) {
                if (f36b.getQuantityBigDecimal() != null) {
                    msg.setQuantity(f36b.getQuantityBigDecimal());
                }
            }
        }

        for (Field97A f97a : seqC.getFieldsByName(Field97A.NAME, Field97A.class)) {
            if ("SAFE".equals(f97a.getQualifier())) {
                msg.setSfkpAcct(f97a.getAccount());
            } else if ("ACOW".equals(f97a.getQualifier())) {
                msg.setAccountOwnerReference(f97a.getAccount());
            }
        }
    }

    private void processSequenceE_Deliver_542(MT542 mt, SwiftTradeMessage msg) {
        MT542.SequenceE seqE = mt.getSequenceE();
        if (seqE == null) return;

        for (Field22F f22f : seqE.getFieldsByName(Field22F.NAME, Field22F.class)) {
            if ("STCO".equals(f22f.getQualifier())) {
                msg.setSettlementConditionIndicator(f22f.getIndicator());
            } else if ("SETR".equals(f22f.getQualifier())) {
                msg.setSettlementConditionCode(f22f.getIndicator());
                msg.setSettlementCode(f22f.getIndicator());
            }
        }

        List<MT542.SequenceE1> seqE1List = mt.getSequenceE1List();
        if (seqE1List != null) {
            for (MT542.SequenceE1 seqE1 : seqE1List) {
                processPartyDetails_Deliver_542(seqE1, msg);
            }
        }

        for (Field94F f94f : seqE.getFieldsByName(Field94F.NAME, Field94F.class)) {
            if ("PSET".equals(f94f.getQualifier())) {
                msg.setPlaceOfSettlement(f94f.getIdentifierCode());
            }
        }
    }

    private void processPartyDetails_Deliver_542(MT542.SequenceE1 seqE1, SwiftTradeMessage msg) {
        for (Field95P f95p : seqE1.getFieldsByName(Field95P.NAME, Field95P.class)) {
            String qualifier = f95p.getQualifier();
            String bic = f95p.getBIC();

            switch (qualifier) {
                case "BUYR":
                    msg.setBuyerBic(bic);
                    msg.setBuyerId(bic);
                    break;
                case "REAG":
                    msg.setReceivingAgentBic(bic);
                    msg.setReceivingAgentId(bic);
                    break;
            }
        }

        for (Field97A f97a : seqE1.getFieldsByName(Field97A.NAME, Field97A.class)) {
            if ("SAFE".equals(f97a.getQualifier())) {
                if (msg.getBuyerSafeAcct() == null && msg.getBuyerBic() != null) {
                    msg.setBuyerSafeAcct(f97a.getAccount());
                } else if (msg.getReceivingAgentSafeAcct() == null && msg.getReceivingAgentBic() != null) {
                    msg.setReceivingAgentSafeAcct(f97a.getAccount());
                }
            }
        }

        for (Field95R f95r : seqE1.getFieldsByName(Field95R.NAME, Field95R.class)) {
            if ("BUYR".equals(f95r.getQualifier())) {
                msg.setBuyerCode(f95r.getProprietaryCode());
            }
        }
    }

    // ================================================================
    // MT543 Processing (Deliver Against Payment)
    // ================================================================

    private void processSequenceA_543(MT543 mt, SwiftTradeMessage msg) {
        MT543.SequenceA seqA = mt.getSequenceA();
        if (seqA == null) return;

        Field23G f23g = seqA.getFieldByName(Field23G.NAME, Field23G.class);
        if (f23g != null) {
            msg.setFunction(f23g.getFunction());
        }

        for (Field20C f20c : seqA.getFieldsByName(Field20C.NAME, Field20C.class)) {
            if ("SEME".equals(f20c.getQualifier())) {
                msg.setTradeReference(f20c.getReference());
            } else if ("PREV".equals(f20c.getQualifier())) {
                msg.setTradeLinkReference(f20c.getReference());
            }
        }
    }

    private void processSequenceB_543(MT543 mt, SwiftTradeMessage msg) {
        MT543.SequenceB seqB = mt.getSequenceB();
        if (seqB == null) return;

        for (Field98A f98a : seqB.getFieldsByName(Field98A.NAME, Field98A.class)) {
            if ("SETT".equals(f98a.getQualifier())) {
                msg.setSettleDateyyyyMMdd(f98a.getDate());
            } else if ("TRAD".equals(f98a.getQualifier())) {
                msg.setTradeDateyyyyMMdd(f98a.getDate());
            }
        }

        for (Field19A f19a : seqB.getFieldsByName(Field19A.NAME, Field19A.class)) {
            if ("DEAL".equals(f19a.getQualifier())) {
                msg.setCurrency1(f19a.getCurrency());
                msg.setAmountTypeCode(f19a.getQualifier());
                if (f19a.getAmountBigDecimal() != null) {
                    msg.setAveragePrice(f19a.getAmountBigDecimal());
                }
            }
        }

        Field35B f35b = seqB.getFieldByName(Field35B.NAME, Field35B.class);
        if (f35b != null) {
            msg.setSecurityId(f35b.getISIN());
            msg.setSecDesc(f35b.getDescription());
        }
    }

    private void processSequenceC_543(MT543 mt, SwiftTradeMessage msg) {
        MT543.SequenceC seqC = mt.getSequenceC();
        if (seqC == null) return;

        for (Field36B f36b : seqC.getFieldsByName(Field36B.NAME, Field36B.class)) {
            if ("SETT".equals(f36b.getQualifier())) {
                if (f36b.getQuantityBigDecimal() != null) {
                    msg.setQuantity(f36b.getQuantityBigDecimal());
                }
            }
        }

        for (Field97A f97a : seqC.getFieldsByName(Field97A.NAME, Field97A.class)) {
            if ("SAFE".equals(f97a.getQualifier())) {
                msg.setSfkpAcct(f97a.getAccount());
            } else if ("ACOW".equals(f97a.getQualifier())) {
                msg.setAccountOwnerReference(f97a.getAccount());
            }
        }
    }

    private void processSequenceE_Deliver_543(MT543 mt, SwiftTradeMessage msg) {
        MT543.SequenceE seqE = mt.getSequenceE();
        if (seqE == null) return;

        for (Field22F f22f : seqE.getFieldsByName(Field22F.NAME, Field22F.class)) {
            if ("STCO".equals(f22f.getQualifier())) {
                msg.setSettlementConditionIndicator(f22f.getIndicator());
            } else if ("SETR".equals(f22f.getQualifier())) {
                msg.setSettlementConditionCode(f22f.getIndicator());
                msg.setSettlementCode(f22f.getIndicator());
            }
        }

        List<MT543.SequenceE1> seqE1List = mt.getSequenceE1List();
        if (seqE1List != null) {
            for (MT543.SequenceE1 seqE1 : seqE1List) {
                processPartyDetails_Deliver_543(seqE1, msg);
            }
        }

        for (Field94F f94f : seqE.getFieldsByName(Field94F.NAME, Field94F.class)) {
            if ("PSET".equals(f94f.getQualifier())) {
                msg.setPlaceOfSettlement(f94f.getIdentifierCode());
            }
        }
    }

    private void processPartyDetails_Deliver_543(MT543.SequenceE1 seqE1, SwiftTradeMessage msg) {
        for (Field95P f95p : seqE1.getFieldsByName(Field95P.NAME, Field95P.class)) {
            String qualifier = f95p.getQualifier();
            String bic = f95p.getBIC();

            switch (qualifier) {
                case "BUYR":
                    msg.setBuyerBic(bic);
                    msg.setBuyerId(bic);
                    break;
                case "REAG":
                    msg.setReceivingAgentBic(bic);
                    msg.setReceivingAgentId(bic);
                    break;
            }
        }

        for (Field97A f97a : seqE1.getFieldsByName(Field97A.NAME, Field97A.class)) {
            if ("SAFE".equals(f97a.getQualifier())) {
                if (msg.getBuyerSafeAcct() == null && msg.getBuyerBic() != null) {
                    msg.setBuyerSafeAcct(f97a.getAccount());
                } else if (msg.getReceivingAgentSafeAcct() == null && msg.getReceivingAgentBic() != null) {
                    msg.setReceivingAgentSafeAcct(f97a.getAccount());
                }
            }
        }

        for (Field95R f95r : seqE1.getFieldsByName(Field95R.NAME, Field95R.class)) {
            if ("BUYR".equals(f95r.getQualifier())) {
                msg.setBuyerCode(f95r.getProprietaryCode());
            }
        }
    }

    /**
     * Process E3 amounts for MT543 (Against Payment)
     */
    private void processSequenceE3_Amounts_543(MT543 mt, SwiftTradeMessage msg) {
        List<MT543.SequenceE3> seqE3List = mt.getSequenceE3List();
        if (seqE3List == null) return;

        for (MT543.SequenceE3 seqE3 : seqE3List) {
            for (Field19A f19a : seqE3.getFieldsByName(Field19A.NAME, Field19A.class)) {
                String qualifier = f19a.getQualifier();
                String currency = f19a.getCurrency();
                BigDecimal amount = f19a.getAmountBigDecimal();

                switch (qualifier) {
                    case "SETT":
                        msg.setSettlementAmountCurrency(currency);
                        msg.setSettlementAmount(amount);
                        msg.setSettlementAmountAsString(f19a.getAmount());
                        break;
                    case "DEAL":
                        msg.setDealAmountCurrency(currency);
                        msg.setDealAmount(amount);
                        msg.setDealAmountAsString(f19a.getAmount());
                        break;
                    case "ACRU":
                        msg.setAccrualAmountCurrency(currency);
                        msg.setAccrualAmount(amount);
                        msg.setAccrualAmountAsString(f19a.getAmount());
                        break;
                    case "CHAR":
                        msg.setChargesAndFeesAmountCurrency(currency);
                        msg.setChargesAndFeesAmount(amount);
                        msg.setChargesAndFeesAmountAsString(f19a.getAmount());
                        break;
                    case "EXEC":
                        msg.setExecutingBrokerAmountCurrency(currency);
                        msg.setExecutingBrokerAmount(amount);
                        msg.setExecutingBrokerAmountAsString(f19a.getAmount());
                        break;
                    case "LOCL":
                        msg.setLocalTaxAmountCurrency(currency);
                        msg.setLocalTaxAmount(amount);
                        msg.setLocalTaxAmountAsString(f19a.getAmount());
                        break;
                    case "LOCO":
                        msg.setForwardComm(amount);
                        break;
                }
            }
        }
    }

    // ================================================================
    // Common Processing Methods
    // ================================================================

    /**
     * Apply settlement type mapping based on settlement code.
     * Matches SwiftGateParser logic:
     * - OWNE -> "External Account Transfer"
     * - OWNI -> "Internal Account Transfer"
     * - default -> settlement code as-is
     */
    private void applySettlementType(SwiftTradeMessage msg) {
        String settlementCode = msg.getSettlementCode();
        if ("OWNE".equals(settlementCode)) {
            msg.setSettlementType(SETTLEMENT_TYPE_EXTERNAL);
        } else if ("OWNI".equals(settlementCode)) {
            msg.setSettlementType(SETTLEMENT_TYPE_INTERNAL);
        } else {
            msg.setSettlementType(settlementCode);
        }
    }

    /**
     * Extract security ISO country code and ISO code from SecurityID or SecDesc.
     * Matches SwiftGateParser logic:
     * - If SecurityID is empty, split SecDesc by '/' and extract parts
     * - Otherwise split SecurityID by '/'
     */
    private void extractSecurityIsoCodes(SwiftTradeMessage msg) {
        String securityId = msg.getSecurityId();
        String secDesc = msg.getSecDesc();

        if (!StringUtils.hasText(securityId)) {
            // Extract from SecDesc
            if (StringUtils.hasText(secDesc)) {
                String[] parts = secDesc.split("/");
                if (parts.length > 2) {
                    msg.setSecurityIsoCountryCode(parts[1]);
                    msg.setSecurityIsoCode(parts[2]);
                }
            }
        } else {
            // Extract from SecurityID
            String[] parts = securityId.split("/");
            if (parts.length > 2) {
                msg.setSecurityIsoCountryCode(parts[1]);
                msg.setSecurityIsoCode(parts[2]);
            }
        }
    }
}

```

```
import java.math.BigDecimal;

/**
 * Business object for SWIFT securities settlement messages (MT540-543).
 * Java equivalent of BO_SwiftMessages from SwiftGateParser C# code.
 * 
 * This class contains all fields needed for CSV trade file generation,
 * matching the exact column structure from the SwiftGateParser parsers.
 */
public class SwiftTradeMessage {

    // ============================================
    // Header Fields (Block 1 & 2)
    // ============================================
    
    private String sourceBic;              // LogicalTerminalAddress from Block1
    private String destinationBic;         // DestinationAddress from Block2
    private String swiftMsgType;           // MessageType from Block2
    private String priority;               // MessagePriority from Block2

    // ============================================
    // General Information (Sequence A - GENL)
    // ============================================
    
    private String side;                   // "BUY" for MT540/541, "SELL" for MT542/543
    private String function;               // :23G: Function of the Message
    private String tradeReference;         // :20C::SEME - Sender's Reference
    private String tradeLinkReference;     // :20C::PREV - Previous Reference
    
    // ============================================
    // Trade Details (Sequence B - TRADDET)
    // ============================================
    
    private String settleDateyyyyMMdd;     // :98A::SETT - Settlement Date
    private String tradeDateyyyyMMdd;      // :98A::TRAD - Trade Date
    private String currency1;              // Currency from :19A::DEAL
    private String amountTypeCode;         // AmountTypeCode from :19A::DEAL
    private BigDecimal averagePrice;       // :90A::DEAL - Price
    
    // ============================================
    // Security Information (Sequence B - TRADDET)
    // ============================================
    
    private String securityId;             // :35B::ISIN - Security ID
    private String secDesc;                // :35B: - Security Description
    private String securityIsoCountryCode; // Extracted from SecDesc or SecurityID
    private String securityIsoCode;        // Extracted from SecDesc or SecurityID
    
    // ============================================
    // Financial Instrument Account (Sequence C - FIAC)
    // ============================================
    
    private BigDecimal quantity;           // :36B::SETT - Quantity
    private String settlementCode;         // Settlement Code (OWNE/OWNI/etc)
    private String settlementType;         // "External Account Transfer" / "Internal Account Transfer"
    private String accountOwnerReference;  // :97A::SAFE - Account Owner Reference
    private String sfkpAcct;               // :97A::SAFE - Safekeeping Account
    
    // ============================================
    // Settlement Details (Sequence E - SETDET)
    // ============================================
    
    private String settlementConditionIndicator; // :22F::STCO - Settlement Condition Indicator
    private String settlementConditionCode;      // :22F::SETR - Settlement Condition Code
    private String placeOfSettlement;            // :94F::PSET - Place of Settlement
    
    // ============================================
    // Party Fields for RECEIVE messages (MT540/MT541)
    // ============================================
    
    private String sellerId;               // :95P::SELL - Seller ID
    private String sellerCode;             // :95P::SELL - Seller Proprietary Code
    private String sellerSafeAcct;         // :97A::SAFE - Seller Safe Account
    private String sellerBic;              // :95P::SELL - Seller BIC
    private String deliveryAgentId;        // :95P::DEAG - Delivery Agent ID
    private String deliveryAgentSafeAcct;  // :97A::SAFE - Delivery Agent Safe Account
    private String deliveryAgentBic;       // :95P::DEAG - Delivery Agent BIC
    
    // ============================================
    // Party Fields for DELIVER messages (MT542/MT543)
    // ============================================
    
    private String buyerId;                // :95P::BUYR - Buyer ID
    private String buyerCode;              // :95P::BUYR - Buyer Proprietary Code
    private String buyerSafeAcct;          // :97A::SAFE - Buyer Safe Account
    private String buyerBic;               // :95P::BUYR - Buyer BIC
    private String receivingAgentId;       // :95P::REAG - Receiving Agent ID
    private String receivingAgentSafeAcct; // :97A::SAFE - Receiving Agent Safe Account
    private String receivingAgentBic;      // :95P::REAG - Receiving Agent BIC
    
    // ============================================
    // Amount Fields for AGAINST PAYMENT messages (MT541/MT543)
    // ============================================
    
    private BigDecimal forwardComm;                  // :19A::LOCO - Local Commission
    private String settlementAmountCurrency;         // :19A::SETT - Settlement Amount Currency
    private BigDecimal settlementAmount;             // :19A::SETT - Settlement Amount
    private String dealAmountCurrency;               // :19A::DEAL - Deal Amount Currency
    private BigDecimal dealAmount;                   // :19A::DEAL - Deal Amount
    private String accrualAmountCurrency;            // :19A::ACRU - Accrual Amount Currency
    private BigDecimal accrualAmount;                // :19A::ACRU - Accrual Amount
    private String chargesAndFeesAmountCurrency;     // :19A::CHAR - Charges Currency
    private BigDecimal chargesAndFeesAmount;         // :19A::CHAR - Charges Amount
    private String executingBrokerAmountCurrency;    // :19A::EXEC - Executing Broker Currency
    private BigDecimal executingBrokerAmount;        // :19A::EXEC - Executing Broker Amount
    private String localTaxAmountCurrency;           // :19A::LOCL - Local Tax Currency
    private BigDecimal localTaxAmount;               // :19A::LOCL - Local Tax Amount
    
    // String versions for CSV output (matching C# *AsString fields)
    private String settlementAmountAsString;
    private String dealAmountAsString;
    private String accrualAmountAsString;
    private String chargesAndFeesAmountAsString;
    private String executingBrokerAmountAsString;
    private String localTaxAmountAsString;
    
    // ============================================
    // Additional fields
    // ============================================
    
    private BigDecimal net;                // Net amount from :19A::SETT
    private String currency2;              // Secondary currency

    // ============================================
    // Getters and Setters
    // ============================================

    public String getSourceBic() {
        return sourceBic;
    }

    public void setSourceBic(String sourceBic) {
        this.sourceBic = sourceBic;
    }

    public String getDestinationBic() {
        return destinationBic;
    }

    public void setDestinationBic(String destinationBic) {
        this.destinationBic = destinationBic;
    }

    public String getSwiftMsgType() {
        return swiftMsgType;
    }

    public void setSwiftMsgType(String swiftMsgType) {
        this.swiftMsgType = swiftMsgType;
    }

    public String getPriority() {
        return priority;
    }

    public void setPriority(String priority) {
        this.priority = priority;
    }

    public String getSide() {
        return side;
    }

    public void setSide(String side) {
        this.side = side;
    }

    public String getFunction() {
        return function;
    }

    public void setFunction(String function) {
        this.function = function;
    }

    public String getTradeReference() {
        return tradeReference;
    }

    public void setTradeReference(String tradeReference) {
        this.tradeReference = tradeReference;
    }

    public String getTradeLinkReference() {
        return tradeLinkReference;
    }

    public void setTradeLinkReference(String tradeLinkReference) {
        this.tradeLinkReference = tradeLinkReference;
    }

    public String getSettleDateyyyyMMdd() {
        return settleDateyyyyMMdd;
    }

    public void setSettleDateyyyyMMdd(String settleDateyyyyMMdd) {
        this.settleDateyyyyMMdd = settleDateyyyyMMdd;
    }

    public String getTradeDateyyyyMMdd() {
        return tradeDateyyyyMMdd;
    }

    public void setTradeDateyyyyMMdd(String tradeDateyyyyMMdd) {
        this.tradeDateyyyyMMdd = tradeDateyyyyMMdd;
    }

    public String getCurrency1() {
        return currency1;
    }

    public void setCurrency1(String currency1) {
        this.currency1 = currency1;
    }

    public String getAmountTypeCode() {
        return amountTypeCode;
    }

    public void setAmountTypeCode(String amountTypeCode) {
        this.amountTypeCode = amountTypeCode;
    }

    public BigDecimal getAveragePrice() {
        return averagePrice;
    }

    public void setAveragePrice(BigDecimal averagePrice) {
        this.averagePrice = averagePrice;
    }

    public String getSecurityId() {
        return securityId;
    }

    public void setSecurityId(String securityId) {
        this.securityId = securityId;
    }

    public String getSecDesc() {
        return secDesc;
    }

    public void setSecDesc(String secDesc) {
        this.secDesc = secDesc;
    }

    public String getSecurityIsoCountryCode() {
        return securityIsoCountryCode;
    }

    public void setSecurityIsoCountryCode(String securityIsoCountryCode) {
        this.securityIsoCountryCode = securityIsoCountryCode;
    }

    public String getSecurityIsoCode() {
        return securityIsoCode;
    }

    public void setSecurityIsoCode(String securityIsoCode) {
        this.securityIsoCode = securityIsoCode;
    }

    public BigDecimal getQuantity() {
        return quantity;
    }

    public void setQuantity(BigDecimal quantity) {
        this.quantity = quantity;
    }

    public String getSettlementCode() {
        return settlementCode;
    }

    public void setSettlementCode(String settlementCode) {
        this.settlementCode = settlementCode;
    }

    public String getSettlementType() {
        return settlementType;
    }

    public void setSettlementType(String settlementType) {
        this.settlementType = settlementType;
    }

    public String getAccountOwnerReference() {
        return accountOwnerReference;
    }

    public void setAccountOwnerReference(String accountOwnerReference) {
        this.accountOwnerReference = accountOwnerReference;
    }

    public String getSfkpAcct() {
        return sfkpAcct;
    }

    public void setSfkpAcct(String sfkpAcct) {
        this.sfkpAcct = sfkpAcct;
    }

    public String getSettlementConditionIndicator() {
        return settlementConditionIndicator;
    }

    public void setSettlementConditionIndicator(String settlementConditionIndicator) {
        this.settlementConditionIndicator = settlementConditionIndicator;
    }

    public String getSettlementConditionCode() {
        return settlementConditionCode;
    }

    public void setSettlementConditionCode(String settlementConditionCode) {
        this.settlementConditionCode = settlementConditionCode;
    }

    public String getPlaceOfSettlement() {
        return placeOfSettlement;
    }

    public void setPlaceOfSettlement(String placeOfSettlement) {
        this.placeOfSettlement = placeOfSettlement;
    }

    // Seller/DeliveryAgent getters and setters (for RECEIVE messages)

    public String getSellerId() {
        return sellerId;
    }

    public void setSellerId(String sellerId) {
        this.sellerId = sellerId;
    }

    public String getSellerCode() {
        return sellerCode;
    }

    public void setSellerCode(String sellerCode) {
        this.sellerCode = sellerCode;
    }

    public String getSellerSafeAcct() {
        return sellerSafeAcct;
    }

    public void setSellerSafeAcct(String sellerSafeAcct) {
        this.sellerSafeAcct = sellerSafeAcct;
    }

    public String getSellerBic() {
        return sellerBic;
    }

    public void setSellerBic(String sellerBic) {
        this.sellerBic = sellerBic;
    }

    public String getDeliveryAgentId() {
        return deliveryAgentId;
    }

    public void setDeliveryAgentId(String deliveryAgentId) {
        this.deliveryAgentId = deliveryAgentId;
    }

    public String getDeliveryAgentSafeAcct() {
        return deliveryAgentSafeAcct;
    }

    public void setDeliveryAgentSafeAcct(String deliveryAgentSafeAcct) {
        this.deliveryAgentSafeAcct = deliveryAgentSafeAcct;
    }

    public String getDeliveryAgentBic() {
        return deliveryAgentBic;
    }

    public void setDeliveryAgentBic(String deliveryAgentBic) {
        this.deliveryAgentBic = deliveryAgentBic;
    }

    // Buyer/ReceivingAgent getters and setters (for DELIVER messages)

    public String getBuyerId() {
        return buyerId;
    }

    public void setBuyerId(String buyerId) {
        this.buyerId = buyerId;
    }

    public String getBuyerCode() {
        return buyerCode;
    }

    public void setBuyerCode(String buyerCode) {
        this.buyerCode = buyerCode;
    }

    public String getBuyerSafeAcct() {
        return buyerSafeAcct;
    }

    public void setBuyerSafeAcct(String buyerSafeAcct) {
        this.buyerSafeAcct = buyerSafeAcct;
    }

    public String getBuyerBic() {
        return buyerBic;
    }

    public void setBuyerBic(String buyerBic) {
        this.buyerBic = buyerBic;
    }

    public String getReceivingAgentId() {
        return receivingAgentId;
    }

    public void setReceivingAgentId(String receivingAgentId) {
        this.receivingAgentId = receivingAgentId;
    }

    public String getReceivingAgentSafeAcct() {
        return receivingAgentSafeAcct;
    }

    public void setReceivingAgentSafeAcct(String receivingAgentSafeAcct) {
        this.receivingAgentSafeAcct = receivingAgentSafeAcct;
    }

    public String getReceivingAgentBic() {
        return receivingAgentBic;
    }

    public void setReceivingAgentBic(String receivingAgentBic) {
        this.receivingAgentBic = receivingAgentBic;
    }

    // Amount field getters and setters

    public BigDecimal getForwardComm() {
        return forwardComm;
    }

    public void setForwardComm(BigDecimal forwardComm) {
        this.forwardComm = forwardComm;
    }

    public String getSettlementAmountCurrency() {
        return settlementAmountCurrency;
    }

    public void setSettlementAmountCurrency(String settlementAmountCurrency) {
        this.settlementAmountCurrency = settlementAmountCurrency;
    }

    public BigDecimal getSettlementAmount() {
        return settlementAmount;
    }

    public void setSettlementAmount(BigDecimal settlementAmount) {
        this.settlementAmount = settlementAmount;
    }

    public String getDealAmountCurrency() {
        return dealAmountCurrency;
    }

    public void setDealAmountCurrency(String dealAmountCurrency) {
        this.dealAmountCurrency = dealAmountCurrency;
    }

    public BigDecimal getDealAmount() {
        return dealAmount;
    }

    public void setDealAmount(BigDecimal dealAmount) {
        this.dealAmount = dealAmount;
    }

    public String getAccrualAmountCurrency() {
        return accrualAmountCurrency;
    }

    public void setAccrualAmountCurrency(String accrualAmountCurrency) {
        this.accrualAmountCurrency = accrualAmountCurrency;
    }

    public BigDecimal getAccrualAmount() {
        return accrualAmount;
    }

    public void setAccrualAmount(BigDecimal accrualAmount) {
        this.accrualAmount = accrualAmount;
    }

    public String getChargesAndFeesAmountCurrency() {
        return chargesAndFeesAmountCurrency;
    }

    public void setChargesAndFeesAmountCurrency(String chargesAndFeesAmountCurrency) {
        this.chargesAndFeesAmountCurrency = chargesAndFeesAmountCurrency;
    }

    public BigDecimal getChargesAndFeesAmount() {
        return chargesAndFeesAmount;
    }

    public void setChargesAndFeesAmount(BigDecimal chargesAndFeesAmount) {
        this.chargesAndFeesAmount = chargesAndFeesAmount;
    }

    public String getExecutingBrokerAmountCurrency() {
        return executingBrokerAmountCurrency;
    }

    public void setExecutingBrokerAmountCurrency(String executingBrokerAmountCurrency) {
        this.executingBrokerAmountCurrency = executingBrokerAmountCurrency;
    }

    public BigDecimal getExecutingBrokerAmount() {
        return executingBrokerAmount;
    }

    public void setExecutingBrokerAmount(BigDecimal executingBrokerAmount) {
        this.executingBrokerAmount = executingBrokerAmount;
    }

    public String getLocalTaxAmountCurrency() {
        return localTaxAmountCurrency;
    }

    public void setLocalTaxAmountCurrency(String localTaxAmountCurrency) {
        this.localTaxAmountCurrency = localTaxAmountCurrency;
    }

    public BigDecimal getLocalTaxAmount() {
        return localTaxAmount;
    }

    public void setLocalTaxAmount(BigDecimal localTaxAmount) {
        this.localTaxAmount = localTaxAmount;
    }

    public String getSettlementAmountAsString() {
        return settlementAmountAsString;
    }

    public void setSettlementAmountAsString(String settlementAmountAsString) {
        this.settlementAmountAsString = settlementAmountAsString;
    }

    public String getDealAmountAsString() {
        return dealAmountAsString;
    }

    public void setDealAmountAsString(String dealAmountAsString) {
        this.dealAmountAsString = dealAmountAsString;
    }

    public String getAccrualAmountAsString() {
        return accrualAmountAsString;
    }

    public void setAccrualAmountAsString(String accrualAmountAsString) {
        this.accrualAmountAsString = accrualAmountAsString;
    }

    public String getChargesAndFeesAmountAsString() {
        return chargesAndFeesAmountAsString;
    }

    public void setChargesAndFeesAmountAsString(String chargesAndFeesAmountAsString) {
        this.chargesAndFeesAmountAsString = chargesAndFeesAmountAsString;
    }

    public String getExecutingBrokerAmountAsString() {
        return executingBrokerAmountAsString;
    }

    public void setExecutingBrokerAmountAsString(String executingBrokerAmountAsString) {
        this.executingBrokerAmountAsString = executingBrokerAmountAsString;
    }

    public String getLocalTaxAmountAsString() {
        return localTaxAmountAsString;
    }

    public void setLocalTaxAmountAsString(String localTaxAmountAsString) {
        this.localTaxAmountAsString = localTaxAmountAsString;
    }

    public BigDecimal getNet() {
        return net;
    }

    public void setNet(BigDecimal net) {
        this.net = net;
    }

    public String getCurrency2() {
        return currency2;
    }

    public void setCurrency2(String currency2) {
        this.currency2 = currency2;
    }

    /**
     * Check if this is a "Receive" message (MT540/MT541)
     */
    public boolean isReceiveMessage() {
        return "540".equals(swiftMsgType) || "541".equals(swiftMsgType);
    }

    /**
     * Check if this is a "Deliver" message (MT542/MT543)
     */
    public boolean isDeliverMessage() {
        return "542".equals(swiftMsgType) || "543".equals(swiftMsgType);
    }

    /**
     * Check if this is an "Against Payment" message (MT541/MT543)
     */
    public boolean isAgainstPayment() {
        return "541".equals(swiftMsgType) || "543".equals(swiftMsgType);
    }

    /**
     * Check if this is a "Free of Payment" message (MT540/MT542)
     */
    public boolean isFreeOfPayment() {
        return "540".equals(swiftMsgType) || "542".equals(swiftMsgType);
    }
}

```

```
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;

import java.io.IOException;
import java.math.BigDecimal;
import java.nio.file.*;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.*;

/**
 * Generates CSV trade files for MT540-543 securities settlement messages.
 * Matches the exact format from SwiftGateParser's ExportToCsv methods.
 * 
 * CSV column structure varies by message type:
 * - MT540/MT542: Basic columns (no amount fields)
 * - MT541/MT543: Basic columns + amount fields
 * 
 * Party columns vary by direction:
 * - RECEIVE (MT540/MT541): Seller*, DeliveryAgent*
 * - DELIVER (MT542/MT543): Buyer*, ReceivingAgent*
 */
@Service
public class CsvTradeFileGenerator {

    private static final Logger log = LoggerFactory.getLogger(CsvTradeFileGenerator.class);

    private final TradeFileProperties properties;

    public CsvTradeFileGenerator(TradeFileProperties properties) {
        this.properties = properties;
    }

    /**
     * Generate CSV file and optionally stage it to GTB folder.
     * 
     * @param message The parsed SWIFT trade message
     * @return Optional containing the final file path if successful
     */
    public Optional<Path> generateAndStage(SwiftTradeMessage message) {
        if (!properties.isEnabled()) {
            log.debug("Trade file generation is disabled");
            return Optional.empty();
        }

        try {
            // Generate file in output directory
            Path outputPath = generateCsvFile(message);
            log.info("Generated trade file: {}", outputPath);

            // Move to staging if configured
            if (properties.isMoveToStaging()) {
                Path stagedPath = moveToStaging(outputPath);
                log.info("Staged trade file to: {}", stagedPath);
                return Optional.of(stagedPath);
            }

            return Optional.of(outputPath);
        } catch (IOException e) {
            log.error("Failed to generate trade file for MT{}", message.getSwiftMsgType(), e);
            return Optional.empty();
        }
    }

    /**
     * Generate CSV file in output directory
     */
    private Path generateCsvFile(SwiftTradeMessage message) throws IOException {
        // Ensure output directory exists
        Path outputDir = Paths.get(properties.getOutputDirectory());
        Files.createDirectories(outputDir);

        // Generate filename
        String filename = generateFilename(message);
        Path filePath = outputDir.resolve(filename);

        // Build CSV content
        List<String> csvLines = buildCsvContent(message);

        // Write file
        Files.write(filePath, csvLines, StandardOpenOption.CREATE, StandardOpenOption.TRUNCATE_EXISTING);

        return filePath;
    }

    /**
     * Generate filename based on pattern: {receiverBic}_MT{msgType}_{function}_{date}_{time}.csv
     */
    private String generateFilename(SwiftTradeMessage message) {
        LocalDateTime now = LocalDateTime.now();
        DateTimeFormatter dateFormatter = DateTimeFormatter.ofPattern(properties.getDateFormat());
        DateTimeFormatter timeFormatter = DateTimeFormatter.ofPattern(properties.getTimeFormat());

        String receiverBic = sanitizeForFilename(message.getDestinationBic());
        String function = sanitizeForFilename(message.getFunction());

        return String.format("%s_MT%s_%s_%s_%s.csv",
                receiverBic != null ? receiverBic : "UNKNOWN",
                message.getSwiftMsgType(),
                function != null ? function : "UNKNOWN",
                now.format(dateFormatter),
                now.format(timeFormatter));
    }

    /**
     * Build CSV content based on message type
     */
    private List<String> buildCsvContent(SwiftTradeMessage message) {
        List<String> lines = new ArrayList<>();
        String delimiter = properties.getDelimiter();

        // Add header row if configured
        if (properties.isIncludeHeader()) {
            lines.add(buildHeaderRow(message, delimiter));
        }

        // Add data row
        lines.add(buildDataRow(message, delimiter));

        return lines;
    }

    /**
     * Build header row based on message type.
     * Matches SwiftGateParser CSV column order exactly.
     */
    private String buildHeaderRow(SwiftTradeMessage message, String delimiter) {
        List<String> headers = new ArrayList<>();

        // Common header columns (all message types)
        headers.addAll(Arrays.asList(
                "SourceBIC",
                "DestinationBIC",
                "SwiftMsgType",
                "Side",
                "Priority",
                "Function",
                "TradeReference",
                "TradeLinkReference",
                "SettleDate",
                "TradeDate",
                "Currency",
                "AmountTypeCode",
                "AveragePrice",
                "SecurityID",
                "SecDesc",
                "SecurityIsoCountryCode",
                "SecurityIsoCode",
                "Quantity",
                "SettlementCode",
                "SettlementType",
                "AccountOwnerReference",
                "SfkpAcct",
                "SettlementConditionIndicator",
                "SettlementConditionCode"
        ));

        // Party-specific columns based on direction
        if (message.isReceiveMessage()) {
            // RECEIVE: Seller, DeliveryAgent
            headers.addAll(Arrays.asList(
                    "SellerID",
                    "SellerCode",
                    "SellerSafeAcct",
                    "SellerBIC",
                    "DeliveryAgentID",
                    "DeliveryAgentSafeAcct",
                    "DeliveryAgentBIC"
            ));
        } else {
            // DELIVER: Buyer, ReceivingAgent
            headers.addAll(Arrays.asList(
                    "BuyerID",
                    "BuyerCode",
                    "BuyerSafeAcct",
                    "BuyerBIC",
                    "ReceivingAgentID",
                    "ReceivingAgentSafeAcct",
                    "ReceivingAgentBIC"
            ));
        }

        // Amount columns for Against Payment messages (MT541/MT543)
        if (message.isAgainstPayment()) {
            headers.addAll(Arrays.asList(
                    "ForwardComm",
                    "SettlementAmountCurrency",
                    "SettlementAmount",
                    "PlaceOfSettlement",
                    "DealAmountCurrency",
                    "DealAmount",
                    "AccrualAmountCurrency",
                    "AccrualAmount",
                    "ChargesAndFeesAmountCurrency",
                    "ChargesAndFeesAmount",
                    "ExecutingBrokerAmountCurrency",
                    "ExecutingBrokerAmount",
                    "LocalTaxAmountCurrency",
                    "LocalTaxAmount"
            ));
        } else {
            // Free of payment just has PlaceOfSettlement
            headers.add("PlaceOfSettlement");
        }

        return String.join(delimiter, headers);
    }

    /**
     * Build data row based on message type.
     * Matches SwiftGateParser CSV data format exactly.
     */
    private String buildDataRow(SwiftTradeMessage message, String delimiter) {
        List<String> values = new ArrayList<>();

        // Common data columns (all message types)
        values.add(safe(message.getSourceBic()));
        values.add(safe(message.getDestinationBic()));
        values.add(safe(message.getSwiftMsgType()));
        values.add(safe(message.getSide()));
        values.add(safe(message.getPriority()));
        values.add(safe(message.getFunction()));
        values.add(safe(message.getTradeReference()));
        values.add(safe(message.getTradeLinkReference()));
        values.add(safe(message.getSettleDateyyyyMMdd()));
        values.add(safe(message.getTradeDateyyyyMMdd()));
        values.add(safe(message.getCurrency1()));
        values.add(safe(message.getAmountTypeCode()));
        values.add(formatDecimal(message.getAveragePrice()));
        values.add(safe(message.getSecurityId()));
        values.add(safe(message.getSecDesc()));
        values.add(safe(message.getSecurityIsoCountryCode()));
        values.add(safe(message.getSecurityIsoCode()));
        values.add(formatDecimal(message.getQuantity()));
        values.add(safe(message.getSettlementCode()));
        values.add(safe(message.getSettlementType()));
        values.add(safe(message.getAccountOwnerReference()));
        values.add(safe(message.getSfkpAcct()));
        values.add(safe(message.getSettlementConditionIndicator()));
        values.add(safe(message.getSettlementConditionCode()));

        // Party-specific columns based on direction
        if (message.isReceiveMessage()) {
            // RECEIVE: Seller, DeliveryAgent
            values.add(safe(message.getSellerId()));
            values.add(safe(message.getSellerCode()));
            values.add(safe(message.getSellerSafeAcct()));
            values.add(safe(message.getSellerBic()));
            values.add(safe(message.getDeliveryAgentId()));
            values.add(safe(message.getDeliveryAgentSafeAcct()));
            values.add(safe(message.getDeliveryAgentBic()));
        } else {
            // DELIVER: Buyer, ReceivingAgent
            values.add(safe(message.getBuyerId()));
            values.add(safe(message.getBuyerCode()));
            values.add(safe(message.getBuyerSafeAcct()));
            values.add(safe(message.getBuyerBic()));
            values.add(safe(message.getReceivingAgentId()));
            values.add(safe(message.getReceivingAgentSafeAcct()));
            values.add(safe(message.getReceivingAgentBic()));
        }

        // Amount columns for Against Payment messages (MT541/MT543)
        if (message.isAgainstPayment()) {
            values.add(formatDecimal(message.getForwardComm()));
            values.add(safe(message.getSettlementAmountCurrency()));
            values.add(formatDecimal(message.getSettlementAmount()));
            values.add(safe(message.getPlaceOfSettlement()));
            values.add(safe(message.getDealAmountCurrency()));
            values.add(formatDecimal(message.getDealAmount()));
            values.add(safe(message.getAccrualAmountCurrency()));
            values.add(formatDecimal(message.getAccrualAmount()));
            values.add(safe(message.getChargesAndFeesAmountCurrency()));
            values.add(formatDecimal(message.getChargesAndFeesAmount()));
            values.add(safe(message.getExecutingBrokerAmountCurrency()));
            values.add(formatDecimal(message.getExecutingBrokerAmount()));
            values.add(safe(message.getLocalTaxAmountCurrency()));
            values.add(formatDecimal(message.getLocalTaxAmount()));
        } else {
            // Free of payment just has PlaceOfSettlement
            values.add(safe(message.getPlaceOfSettlement()));
        }

        return String.join(delimiter, values);
    }

    /**
     * Move file to staging directory
     */
    private Path moveToStaging(Path sourcePath) throws IOException {
        Path stagingDir = Paths.get(properties.getStagingDirectory());
        Files.createDirectories(stagingDir);

        Path targetPath = stagingDir.resolve(sourcePath.getFileName());

        // Use copy then delete for cross-filesystem moves
        Files.copy(sourcePath, targetPath, StandardCopyOption.REPLACE_EXISTING);

        if (properties.isDeleteAfterMove()) {
            Files.delete(sourcePath);
            log.debug("Deleted original file after move: {}", sourcePath);
        } else {
            // Move to archive instead of delete
            archiveFile(sourcePath);
        }

        return targetPath;
    }

    /**
     * Archive processed file
     */
    private void archiveFile(Path sourcePath) throws IOException {
        Path archiveDir = Paths.get(properties.getArchiveDirectory());
        Files.createDirectories(archiveDir);

        Path archivePath = archiveDir.resolve(sourcePath.getFileName());
        Files.move(sourcePath, archivePath, StandardCopyOption.REPLACE_EXISTING);
        log.debug("Archived file to: {}", archivePath);
    }

    /**
     * Return empty string for null values
     */
    private String safe(String value) {
        return value != null ? escapeForCsv(value) : "";
    }

    /**
     * Format BigDecimal for CSV output
     */
    private String formatDecimal(BigDecimal value) {
        return value != null ? value.toPlainString() : "";
    }

    /**
     * Escape value for CSV (handle commas, quotes, newlines)
     */
    private String escapeForCsv(String value) {
        if (value == null) {
            return "";
        }
        // If value contains delimiter, quote, or newline, wrap in quotes and escape quotes
        if (value.contains(",") || value.contains("\"") || value.contains("\n") || value.contains("\r")) {
            return "\"" + value.replace("\"", "\"\"") + "\"";
        }
        return value;
    }

    /**
     * Sanitize value for use in filename
     */
    private String sanitizeForFilename(String value) {
        if (value == null) {
            return null;
        }
        // Remove or replace characters not allowed in filenames
        return value.replaceAll("[^a-zA-Z0-9_-]", "");
    }
}

```
