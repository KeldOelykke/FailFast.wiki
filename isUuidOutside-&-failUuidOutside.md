[UuidOutsideTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/uuids/UuidOutsideTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableOutsideFailNoMessage() {
		UUID valueA = new UUID(0, 121);
		UUID valueMin = new UUID(0, 122);
		UUID valueMax = new UUID(0, 123);
		try
		{
			if(checker.isUuidOutside(this, valueA, valueMin, valueMax))
			{
				failer.failUuidOutside(this, "valueA");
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
		UUID valueA = new UUID(0, 122);
		UUID valueMin = new UUID(0, 124);
		UUID valueMax = new UUID(0, 123);
		try
		{
			if(checker.isUuidOutside(this, valueA, valueMin, valueMax))
			{
				failer.failUuidOutside(this, "valueA", "Extra info goes here");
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
		UUID valueA = new UUID(0, 123);
		UUID valueMin = new UUID(0, 123);
		UUID valueMax = new UUID(0, 124);
		if(checker.isUuidOutside(this, valueA, valueMin, valueMax))
		{
			failer.failUuidOutside(this, "valueA");
		}
		assertTrue("Expected valueA & valueMin to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	
	
	// 4th - corner cases
	
	@Test(expected=FailFastException.class)
	public void testComparableOutsideFailComparableMin() {
		UUID valueA = new UUID(Long.MIN_VALUE, Long.MIN_VALUE);
		UUID valueMin = new UUID(Long.MIN_VALUE, Long.MIN_VALUE + 1);
		UUID valueMax = new UUID(Long.MAX_VALUE, Long.MAX_VALUE);
		try
		{
			if(checker.isUuidOutside(this, valueA, valueMin, valueMax))
			{
				failer.failUuidOutside(this, "valueA");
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
		UUID valueA = new UUID(Long.MAX_VALUE, Long.MAX_VALUE);
		UUID valueMin = new UUID(Long.MIN_VALUE, Long.MIN_VALUE);
		UUID valueMax = new UUID(Long.MAX_VALUE, Long.MAX_VALUE - 1);
		try
		{
			if(checker.isUuidOutside(this, valueA, valueMin, valueMax))
			{
				failer.failUuidOutside(this, "valueA", "Extra info goes here");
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
	public void testUuidOutsideFailMinusZeroVsZero() {
		UUID valueA = new UUID(0, 1);
		UUID valueMin = new UUID(0, 0);
		UUID valueMax = new UUID(0, 0);
		try
		{
			if(checker.isUuidOutside(this, valueA, valueMin, valueMax))
			{
				failer.failUuidOutside(this, "valueA", "Extra info goes here");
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

*UuidOutsideTest.testUuidOutsideFailMinusZeroVsZero: UUID 'valueA'(00000000-0000-0000-0000-000000000001) is outside UUID range [00000000-0000-0000-0000-000000000000;00000000-0000-0000-0000-000000000000]. Extra info goes here.*

*UuidOutsideTest.testComparableOutsideFailMessage: UUID 'valueA'(00000000-0000-0000-0000-00000000007a) is outside UUID range [00000000-0000-0000-0000-00000000007c;00000000-0000-0000-0000-00000000007b]. Extra info goes here.*

*UuidOutsideTest.testComparableOutsideFailComparableMax: UUID 'valueA'(7fffffff-ffff-ffff-7fff-ffffffffffff) is outside UUID range [80000000-0000-0000-8000-000000000000;7fffffff-ffff-ffff-7fff-fffffffffffe]. Extra info goes here.*

*UuidOutsideTest.testComparableOutsideFailComparableMin: UUID 'valueA'(80000000-0000-0000-8000-000000000000) is outside UUID range [80000000-0000-0000-8000-000000000001;7fffffff-ffff-ffff-7fff-ffffffffffff].*

*UuidOutsideTest.testComparableOutsideFailNoMessage: UUID 'valueA'(00000000-0000-0000-0000-000000000079) is outside UUID range [00000000-0000-0000-0000-00000000007a;00000000-0000-0000-0000-00000000007b].*
