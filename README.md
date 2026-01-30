# test24

```
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;

import java.nio.file.Path;
import java.util.Optional;

/**
 * Example integration of CSV trade file generation into MessageProcessorService.
 * 
 * This shows how to integrate the trade file generator with your existing
 * MT540-543 message processing flow.
 * 
 * Key integration points:
 * 1. Inject SwiftTradeMessageMapper and CsvTradeFileGenerator
 * 2. After successful database insert, map the Prowide MT object to SwiftTradeMessage
 * 3. Call generateAndStage() to create and move the CSV file
 * 4. Update pmgMessage.comments with trade file info
 */
@Service
public class MessageProcessorServiceWithTradeFile {

    private static final Logger log = LoggerFactory.getLogger(MessageProcessorServiceWithTradeFile.class);

    private final SwiftTradeMessageMapper tradeMessageMapper;
    private final CsvTradeFileGenerator csvTradeFileGenerator;
    
    // Your existing DAOs
    // private final TransactionDao transactionDao;
    // private final PmgMqSwiftDao pmgMqSwiftDao;

    public MessageProcessorServiceWithTradeFile(
            SwiftTradeMessageMapper tradeMessageMapper,
            CsvTradeFileGenerator csvTradeFileGenerator) {
        this.tradeMessageMapper = tradeMessageMapper;
        this.csvTradeFileGenerator = csvTradeFileGenerator;
    }

    /**
     * Process MT540 (Receive Free of Payment)
     */
    public void processMT540(MT540 mt540, Object pmgMessage, Long idPmgMQSwift) {
        log.info("Processing MT540 for idPmgMQSwift: {}", idPmgMQSwift);

        // =========================================================
        // STEP 1: Your existing processing (parse, validate, store)
        // =========================================================
        // ... existing logic to:
        // - Parse message fields
        // - Call stored procedures (cltInstransactionActivity, cltInstransactionDetailActivity)
        // - Update pmgMQSwift status

        // =========================================================
        // STEP 2: Generate CSV trade file (NEW)
        // =========================================================
        String tradeFileInfo = generateTradeFile540(mt540);

        // =========================================================
        // STEP 3: Update comments with trade file info (NEW)
        // =========================================================
        String comments = String.format(
                "From PMG Process to cltSwiftTransaction bl and cltSwiftTransactionDetail bl %s",
                tradeFileInfo
        );
        
        // pmgMessage.setComments(comments);
        // pmgMqSwiftDao.updateComments(idPmgMQSwift, comments);
        
        log.info("MT540 processing complete with comments: {}", comments);
    }

    /**
     * Process MT541 (Receive Against Payment)
     */
    public void processMT541(MT541 mt541, Object pmgMessage, Long idPmgMQSwift) {
        log.info("Processing MT541 for idPmgMQSwift: {}", idPmgMQSwift);

        // ... existing processing ...

        // Generate CSV trade file
        String tradeFileInfo = generateTradeFile541(mt541);

        String comments = String.format(
                "From PMG Process to cltSwiftTransaction bl and cltSwiftTransactionDetail bl %s",
                tradeFileInfo
        );
        
        log.info("MT541 processing complete with comments: {}", comments);
    }

    /**
     * Process MT542 (Deliver Free of Payment)
     */
    public void processMT542(MT542 mt542, Object pmgMessage, Long idPmgMQSwift) {
        log.info("Processing MT542 for idPmgMQSwift: {}", idPmgMQSwift);

        // ... existing processing ...

        // Generate CSV trade file
        String tradeFileInfo = generateTradeFile542(mt542);

        String comments = String.format(
                "From PMG Process to cltSwiftTransaction bl and cltSwiftTransactionDetail bl %s",
                tradeFileInfo
        );
        
        log.info("MT542 processing complete with comments: {}", comments);
    }

    /**
     * Process MT543 (Deliver Against Payment)
     */
    public void processMT543(MT543 mt543, Object pmgMessage, Long idPmgMQSwift) {
        log.info("Processing MT543 for idPmgMQSwift: {}", idPmgMQSwift);

        // ... existing processing ...

        // Generate CSV trade file
        String tradeFileInfo = generateTradeFile543(mt543);

        String comments = String.format(
                "From PMG Process to cltSwiftTransaction bl and cltSwiftTransactionDetail bl %s",
                tradeFileInfo
        );
        
        log.info("MT543 processing complete with comments: {}", comments);
    }

    // ================================================================
    // Trade File Generation Methods
    // ================================================================

    private String generateTradeFile540(MT540 mt540) {
        try {
            SwiftTradeMessage tradeMessage = tradeMessageMapper.mapMT540(mt540);
            Optional<Path> filePath = csvTradeFileGenerator.generateAndStage(tradeMessage);
            
            if (filePath.isPresent()) {
                log.info("Generated MT540 trade file: {}", filePath.get());
                return ":Created Trade File: " + filePath.get().getFileName();
            } else {
                log.warn("MT540 trade file generation skipped or disabled");
                return ":Trade File Skipped";
            }
        } catch (Exception e) {
            log.error("Failed to generate MT540 trade file", e);
            return ":Trade File Error: " + e.getMessage();
        }
    }

    private String generateTradeFile541(MT541 mt541) {
        try {
            SwiftTradeMessage tradeMessage = tradeMessageMapper.mapMT541(mt541);
            Optional<Path> filePath = csvTradeFileGenerator.generateAndStage(tradeMessage);
            
            if (filePath.isPresent()) {
                log.info("Generated MT541 trade file: {}", filePath.get());
                return ":Created Trade File: " + filePath.get().getFileName();
            } else {
                log.warn("MT541 trade file generation skipped or disabled");
                return ":Trade File Skipped";
            }
        } catch (Exception e) {
            log.error("Failed to generate MT541 trade file", e);
            return ":Trade File Error: " + e.getMessage();
        }
    }

    private String generateTradeFile542(MT542 mt542) {
        try {
            SwiftTradeMessage tradeMessage = tradeMessageMapper.mapMT542(mt542);
            Optional<Path> filePath = csvTradeFileGenerator.generateAndStage(tradeMessage);
            
            if (filePath.isPresent()) {
                log.info("Generated MT542 trade file: {}", filePath.get());
                return ":Created Trade File: " + filePath.get().getFileName();
            } else {
                log.warn("MT542 trade file generation skipped or disabled");
                return ":Trade File Skipped";
            }
        } catch (Exception e) {
            log.error("Failed to generate MT542 trade file", e);
            return ":Trade File Error: " + e.getMessage();
        }
    }

    private String generateTradeFile543(MT543 mt543) {
        try {
            SwiftTradeMessage tradeMessage = tradeMessageMapper.mapMT543(mt543);
            Optional<Path> filePath = csvTradeFileGenerator.generateAndStage(tradeMessage);
            
            if (filePath.isPresent()) {
                log.info("Generated MT543 trade file: {}", filePath.get());
                return ":Created Trade File: " + filePath.get().getFileName();
            } else {
                log.warn("MT543 trade file generation skipped or disabled");
                return ":Trade File Skipped";
            }
        } catch (Exception e) {
            log.error("Failed to generate MT543 trade file", e);
            return ":Trade File Error: " + e.getMessage();
        }
    }
}
```
