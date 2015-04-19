[IntegerGreaterOrEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/integers/IntegerGreaterOrEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableGreaterFailNoMessage() {
		int valueA = 125;
		int valueB = 124;
		try
		{
			if(checker.isIntegerGreaterOrEquals(this, valueA, valueB))
			{
				failer.failIntegerGreaterOrEquals(this, "valueA", "valueB");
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
	public void testComparableGreaterFailMessage() {
		int valueA = 124;
		int valueB = -124;
		try
		{
			if(checker.isIntegerGreaterOrEquals(this, valueA, valueB))
			{
				failer.failIntegerGreaterOrEquals(this, "valueA", "valueB", "Extra info goes here");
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
	public void testComparableEqualsFailNoMessage() {
		int valueA = -124;
		int valueB = -124;
		try
		{
			if(checker.isIntegerGreaterOrEquals(this, valueA, valueB))
			{
				failer.failIntegerGreaterOrEquals(this, "valueA", "valueB");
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
	public void testComparableEqualsFailMessage() {
		int valueA = 125;
		int valueB = 125;
		try
		{
			if(checker.isIntegerGreaterOrEquals(this, valueA, valueB))
			{
				failer.failIntegerGreaterOrEquals(this, "valueA", "valueB", "Extra info goes here");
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
	public void testComparableGreaterOrEqualsNoFail() {
		int valueA = 122;
		int valueB = 123;
		if(checker.isIntegerGreaterOrEquals(this, valueA, valueB))
		{
			failer.failIntegerGreaterOrEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}


***

*IntegerGreaterOrEqualsTest.testComparableEqualsFailNoMessage: Integer 'valueA'(-124) is greater than or equal to Integer 'valueB'(-124).*

*IntegerGreaterOrEqualsTest.testComparableGreaterFailMessage: Integer 'valueA'(124) is greater than or equal to Integer 'valueB'(-124). Extra info goes here.*

*IntegerGreaterOrEqualsTest.testComparableEqualsFailMessage: Integer 'valueA'(125) is greater than or equal to Integer 'valueB'(125). Extra info goes here.*

*IntegerGreaterOrEqualsTest.testComparableGreaterFailNoMessage: Integer 'valueA'(125) is greater than or equal to Integer 'valueB'(124).*