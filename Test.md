![Test](http://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/jcook135/server-plus-sk0-005/main/test.txt)

<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use Smalot\PdfParser\Parser;

class PdfToText extends Command
{
    /**
     * The name and signature of the console command.
     *
     * @var string
     */
    protected $signature = 'readpdf';

    /**
     * The console command description.
     *
     * @var string
     */
    protected $description = 'Command description';

    /**
     * Create a new command instance.
     *
     * @return void
     */
    public function __construct()
    {
        parent::__construct();
    }

    /**
     * Execute the console command.
     *
     * @return int
     */
    public function handle()
    {
        $objectives = ['1.1', '1.2', '1.3', '1.4', '1.5', '1.6',
                       '2.1', '2.2', '2.3', '2.4', '2.5', '2.6', '2.7', '2.8',
                       '3.1', '3.2', '3.3', '3.4', '3.5', '3.6',
                       '4.1', '4.2', '4.3',
                       '5.1', '5.2', '5.3',
                       '6.1', '6.2', '6.3', '6.4', '6.5', '6.6', '6.7'];

        $base_path = env('PDF_PROCESSING_DIR');
        $parser = new Parser();

        $filenames = scandir($base_path);
    
        $file_contents = array();

        foreach ($filenames as $filename) {
            if (preg_match("/.+\.pdf$/", $filename)) {
                $pdf = $parser->parseFile($base_path.$filename);
                $text = $pdf->getText();

                array_push($file_contents, $filename, $text);
            }
        }
        
        $report_name = 'report.txt';

        // Delete old report if it exists
        if (file_exists($base_path.$report_name)) {
            unlink($base_path.$report_name);
        }

        $headers = array_keys($file_contents);
        echo $headers[0];
        echo $file_contents['jacobcook.pdf'];

        foreach($file_contents as $filename => $text) {
           // $hello = $file_contents['jacobcook.pdf'];
            $report_file = fopen($base_path.'report.txt', 'a');

            $missed_objectives = array();
            foreach($objectives as $objective) {
                $objective_array = preg_split ("/\./", $objective);
                $major = $objective_array[0];
                $minor = $objective_array[1];

                if (preg_match("/$major\s*\.\s*$minor+/", $text, $matches)) {
                    $missed_objectives[] = $objective;
                }
            }

            fwrite($report_file, $headers[$filename]."\r\n");
            fwrite($report_file, implode("\r\n", $missed_objectives));
            fclose($report_file);

            unset($file);
        }
    
        return 0;
    }
}