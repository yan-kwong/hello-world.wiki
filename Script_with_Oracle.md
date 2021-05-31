###### LIVE #####
logpath=/export/home/projadm/script/syn/daily_data_plan_p2/log
connect_str=test/test@test_DB


process_daily_data_plan()
{
sqlplus -s $connect_str << SQL
set feedback off
set verify off
set trimspool on
set lines 100 pages 200 linesize 250
set serveroutput on buffer 2500000

ALTER SESSION SET NLS_DATE_FORMAT='YYYYMMDDHH24MISS';
spool $logpath/$logfolder/daily_data_plan.log.$timestamp APPEND

declare

        v_card_type             number;
        v_card_in               number;
        v_rc                    number;
        v_md_cnt                number;
        v_rm                    varchar2(256);
        v_tbal                  number;
        v_sm_tmpl               sm_queue.sm_temp_type%type;

        thedate                 varchar2(20) := sysdate;
        -- 20130424
        --thedate               varchar2(20) := sysdate - 1;
        diffdate                varchar2(20);
        v_expdate               varchar2(20);
        v_status                card_vas_pkg.status%type;
        ------ Get daily record ------
        cursor v_daily_term_rec is
        select A.CARD_MSISDN, A.DATA_DAY_PLAN, A.ACT_ID, A.PERIOD, A.USAGE_CNT, A.START_DATE, A.END_DATE, A.UPD_DATE, A.CRE_DATE fr
om CARD_DAY_PLAN A, DATA_DAY_PLAN_INFO B where A.DATA_DAY_PLAN = B.DATA_DAY_PLAN and (A.END_DATE < thedate or A.USAGE_CNT >= B.MAX_
USAGE);

        v_vas      card_vas.vas_code%type;
        v_cnt      number;
        --20161105s
        v_vas_cnt  number;
        --20161105e
begin

        DBMS_OUTPUT.PUT_LINE('--- CHECKING TIME : '|| thedate || ' SYSDATE : '||sysdate||' ---');

        for v_term_list in v_daily_term_rec loop

                begin
                        select status into v_status
                        from card_vas_pkg where card_msisdn=v_term_list.CARD_MSISDN and VAS_PKG_ID=v_term_list.DATA_DAY_PLAN;

                        if v_status <> hdr_def.VAS_STATUS_TERM then
                                pkg_hbx.term_day_plan(v_term_list.CARD_MSISDN, v_term_list.DATA_DAY_PLAN, v_rc);
                                if v_rc = 0 then
                                        commit;
                                        DBMS_OUTPUT.PUT_LINE('Success - VAS PKG ' || v_term_list.DATA_DAY_PLAN || ' for card ' ||v_
term_list.card_msisdn || ' is terminated. Date : ' || thedate ||', Now : '|| sysdate);
                                else
                                        rollback;
                                        DBMS_OUTPUT.PUT_LINE('Failure - To Terminate VAS PKG ' || v_term_list.DATA_DAY_PLAN || ' fo
r card ' ||v_term_list.card_msisdn || ' with rc='||v_rc);
                                end if;
                        else
                                DBMS_OUTPUT.PUT_LINE('Failure - To Terminate VAS PKG ' || v_term_list.DATA_DAY_PLAN || ' for card '
 ||v_term_list.card_msisdn || ' with status = '||v_status);
                        end if;

                exception
                        when others then
                                /***20170105s***/
                                select count(*) into v_vas_cnt from vas_pkg_contain_vas where vas_code=v_term_list.DATA_DAY_PLAN;
                                if v_vas_cnt > 1 then
                                        rollback;
                                else
                                /***20170105e***/
                                        rollback;
                                        DBMS_OUTPUT.PUT_LINE('ERROR - sqlcode : '|| sqlcode ||', sqlerrm : ' || substr(sqlerrm, 1,
255) ||', Card : ' ||v_term_list.card_msisdn|| 'Vas Code : '||v_vas);
                                /***20170105s***/
                                end if;
                                /***20170105e***/
                end;

        end loop;
exception
        when others then
                DBMS_OUTPUT.PUT_LINE('ERROR - sqlcode : '|| sqlcode ||', sqlerrm : ' || substr(sqlerrm, 1, 255));
end;
/
spool off
exit
SQL
}



# main ()
while :
do

        #reset for the name as it is a loop..
        timestamp=`date +'%Y%m%d'`
        logfolder=`date +'%Y%m'`

        # mkdir and file if not exist
        mkdir -p $logpath/$logfolder

        if [ ! -f $logpath/$logfolder/daily_data_plan.log.$timestamp ]
        then
                touch $logpath/$logfolder/daily_data_plan.log.$timestamp
        fi

        # check if exit the script
        if [ -f $logpath/stop_update_daily_data_plan ]
        then
                exit
        fi

        # connect to db to query and update
        process_daily_data_plan

        sleep 60
done

exit
