[DateOutsideTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/dates/DateOutsideTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableOutsideFailNoMessage() {
		Date valueA = new Date(121000);
		Date valueMin = new Date(122000);
		Date valueMax = new Date(123000);
		try
		{
			if(checker.isDateOutside(this, valueA, valueMin, valueMax))
			{
				failer.failDateOutside(this, "valueA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testComparableOutsideFailMessage() {
		Date valueA = new Date(122000);
		Date valueMin = new Date(124000);
		Date valueMax = new Date(123000);
		try
		{
			if(checker.isDateOutside(this, valueA, valueMin, valueMax))
			{
				failer.failDateOutside(this, "valueA", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test
	public void testComparableOutsideNoFail() {
		Date valueA = new Date(123000);
		Date valueMin = new Date(123000);
		Date valueMax = new Date(124000);
		if(checker.isDateOutside(this, valueA, valueMin, valueMax))
		{
			failer.failDateOutside(this, "valueA");
		}
		assertTrue("Expected valueA & valueMin to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	
	
	// 4th - corner cases
	
	@Test(expected=FailFastException.class)
	public void testComparableOutsideFailComparableMin() {
		Date valueA = new Date(Long.MIN_VALUE);
		Date valueMin = new Date(Long.MIN_VALUE + 1);
		Date valueMax = new Date(Long.MAX_VALUE);
		try
		{
			if(checker.isDateOutside(this, valueA, valueMin, valueMax))
			{
				failer.failDateOutside(this, "valueA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testComparableOutsideFailComparableMax() {
		Date valueA = new Date(Long.MAX_VALUE);
		Date valueMin = new Date(Long.MIN_VALUE);
		Date valueMax = new Date(Long.MAX_VALUE - 1);
		try
		{
			if(checker.isDateOutside(this, valueA, valueMin, valueMax))
			{
				failer.failDateOutside(this, "valueA", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testDateOutsideFailMinusZeroVsZero() {
		Date valueA = new Date(1);
		Date valueMin = new Date(0);
		Date valueMax = new Date(0);
		try
		{
			if(checker.isDateOutside(this, valueA, valueMin, valueMax))
			{
				failer.failDateOutside(this, "valueA", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}

***

*DateOutsideTest.testComparableOutsideFailMessage: Date 'valueA'(Thu Jan 01 01:02:02 CET 1970) is outside Date range [Thu Jan 01 01:02:04 CET 1970;Thu Jan 01 01:02:03 CET 1970]. Extra info goes here.*

*DateOutsideTest.testComparableOutsideFailComparableMax: Date 'valueA'(Sun Aug 17 08:12:55 CET 292278994) is outside Date range [Sun Dec 02 17:47:04 CET 292269055;Sun Aug 17 08:12:55 CET 292278994]. Extra info goes here.*

*DateOutsideTest.testComparableOutsideFailComparableMin: Date 'valueA'(Sun Dec 02 17:47:04 CET 292269055) is outside Date range [Sun Dec 02 17:47:04 CET 292269055;Sun Aug 17 08:12:55 CET 292278994].*

*DateOutsideTest.testDateOutsideFailMinusZeroVsZero: Date 'valueA'(Thu Jan 01 01:00:00 CET 1970) is outside Date range [Thu Jan 01 01:00:00 CET 1970;Thu Jan 01 01:00:00 CET 1970]. Extra info goes here.*

*DateOutsideTest.testComparableOutsideFailNoMessage: Date 'valueA'(Thu Jan 01 01:02:01 CET 1970) is outside Date range [Thu Jan 01 01:02:02 CET 1970;Thu Jan 01 01:02:03 CET 1970].*